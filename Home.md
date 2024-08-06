# Building a Blackjack Application in Java

This guide will walk you through building a simple Blackjack application in Java. Follow the steps below to create the application, using the `Ansi` library for colored console output and various Java features to handle game logic and user input.

## Step-by-Step Instructions

### 1. Project Setup

1. **Create a New Java Project:**
   - Open your IDE (e.g., IntelliJ IDEA, Eclipse) and create a new Java project.
   - Ensure your project uses at least JDK 8.

2. **Set Up the Package:**
   - Create a package named `com.varoon.ebp.blackjack`.

### 2. Add `Ansi` Library

3. **Include the Jansi Library:**
   - Download the Jansi library JAR file from [Jansi GitHub](https://github.com/fusesource/jansi) or add it as a dependency in your project if using Maven or Gradle.
   - If using Maven, add the following dependency in your `pom.xml`:

     ```xml
     <dependency>
         <groupId>org.fusesource.jansi</groupId>
         <artifactId>jansi</artifactId>
         <version>2.4.0</version>
     </dependency>
     ```

4. **Initialize Ansi:**
   - At the start of your program, use `AnsiConsole.systemInstall()` to enable ANSI support in the console.

### 3. Create the Card Class

5. **Create a `Card` Class:**
   - Define a class `Card` in the package `com.varoon.ebp.blackjack`.
   - **Fields:**
     ```java
     private final String suit;
     private final String rank;
     ```

6. **Constructor for Card:**
   - Write a constructor to initialize `suit` and `rank`.
   - Example:
     ```java
     public Card(String suit, String rank) {
         this.suit = suit;
         this.rank = rank;
     }
     ```

7. **Implement Rank Value Calculation:**
   - Add a method `rankValue()` to return the numeric value of the card.
     ```java
     public int rankValue() {
         if ("JQK".contains(rank)) {
             return 10;
         } else if (rank.equals("A")) {
             return 1;
         } else {
             return Integer.parseInt(rank);
         }
     }
     ```

8. **Implement Card Display with Ansi:**
   - Add a method `display()` to show the card with colors using `Ansi`.
     ```java
     public String display() {
         String[] lines = new String[7];
         lines[0] = "┌─────────┐";
         lines[1] = String.format("│%s%s       │", rank, rank.equals("10") ? "" : " ");
         lines[2] = "│         │";
         lines[3] = String.format("│    %s    │", suit);
         lines[4] = "│         │";
         lines[5] = String.format("│       %s%s│", rank.equals("10") ? "" : " ", rank);
         lines[6] = "└─────────┘";

         Ansi.Color cardColor = "♥♦".contains(suit) ? Ansi.Color.RED : Ansi.Color.BLACK;
         return ansi()
                 .fg(cardColor).toString()
                 + String.join(ansi().cursorDown(1)
                                     .cursorLeft(11)
                                     .toString(), lines);
     }
     ```

9. **Override `toString` Method:**
   - Implement a string representation for debugging purposes.
     ```java
     @Override
     public String toString() {
         return "Card {" +
                 "suit=" + suit +
                 ", rank=" + rank +
                 '}';
     }
     ```

10. **Implement Equality and Hash Code:**
    - Override `equals()` and `hashCode()` methods.
    - Example:
      ```java
      @Override
      public boolean equals(Object o) {
          if (this == o) return true;
          if (o == null || getClass() != o.getClass()) return false;

          Card card = (Card) o;

          if (!suit.equals(card.suit)) return false;
          return rank.equals(card.rank);
      }

      @Override
      public int hashCode() {
          int result = suit.hashCode();
          result = 31 * result + rank.hashCode();
          return result;
      }
      ```

### 4. Create the Deck Class

11. **Create a `Deck` Class:**
    - Define a class `Deck` in the package `com.varoon.ebp.blackjack`.
    - **Fields:**
      ```java
      private final List<Card> cards = new ArrayList<>();
      ```

12. **Initialize the Deck:**
    - In the `Deck` constructor, create all 52 cards.
    - Example:
      ```java
      public Deck() {
          List<String> cardValues = List.of("A", "2", "3", "4", "5", "6", "7", "8", "9", "10", "J", "Q", "K");
          List<String> suits = List.of("♠", "♦", "♥", "♣");
          for (String suit : suits) {
              for (String cardValue : cardValues) {
                  cards.add(new Card(suit, cardValue));
              }
          }
          Collections.shuffle(cards);
      }
      ```

13. **Shuffle the Deck:**
    - Use `Collections.shuffle(cards)` to randomize the order of the cards.

14. **Implement `draw` Method:**
    - Remove and return the top card.
    - Example:
      ```java
      public Card draw() {
          if (cards.isEmpty()) {
              throw new IllegalStateException("Cannot draw from an empty deck.");
          }
          return cards.remove(0);
      }
      ```

15. **Implement `size` Method:**
    - Return the number of remaining cards.
    - Example:
      ```java
      public int size() {
          return cards.size();
      }
      ```

### 5. Set Up the Game Class

16. **Create a `Game` Class:**
    - Define a class `Game` in the package `com.varoon.ebp.blackjack`.
    - **Fields:**
      ```java
      private final Deck deck;
      private final List<Card> dealerHand = new ArrayList<>();
      private final List<Card> playerHand = new ArrayList<>();
      ```

17. **Initialize the Game:**
    - Initialize the deck and both hands.
    - Example:
      ```java
      public Game() {
          deck = new Deck();
      }
      ```

18. **Implement `initialDeal` Method:**
    - Deal two cards to both the player and the dealer.
    - Example:
      ```java
      public void initialDeal() {
          playerHand.add(deck.draw());
          dealerHand.add(deck.draw());
          playerHand.add(deck.draw());
          dealerHand.add(deck.draw());
      }
      ```

### 6. Implement the Game Logic

19. **Implement `play` Method:**
    - Add a method `play()` to manage the main game loop.
    - Example logic:
      ```java
      public void play() {
          boolean playerBusted = false;
          while (!playerBusted) {
              displayGameState();
              String playerChoice = inputFromPlayer().toLowerCase();
              if (playerChoice.startsWith("s")) {
                  break;
              }
              if (playerChoice.startsWith("h")) {
                  playerHand.add(deck.draw());
                  if (handValueOf(playerHand) > 21) {
                      playerBusted = true;
                  }
              } else {
                  System.out.println("You need to [H]it or [S]tand");
              }
          }

          if (!playerBusted) {
              while (handValueOf(dealerHand) <= 16) {
                  dealerHand.add(deck.draw());
              }
          }

          displayFinalGameState();

          if (playerBusted) {
              System.out.println("You Busted, so you lose.  💸");
          } else if (handValueOf(dealerHand) > 21) {
              System.out.println("Dealer went BUST, Player wins! Yay for you!! 💵");
          } else if (handValueOf(dealerHand) < handValueOf(playerHand)) {
              System.out.println("You beat the Dealer! 💵");
          } else if (handValueOf(dealerHand) == handValueOf(playerHand)) {
              System.out.println("Push: You tie with the Dealer. 💸");
          } else {
              System.out.println("You lost to the Dealer. 💸");
          }
      }
      ```

20. **Determine Hand Value:**
    - Add a method `handValueOf(List<Card> hand)` to calculate hand values.
    - Example:
      ```java
      public int handValueOf(List<Card> hand) {
          int handValue = hand
                  .stream()
                  .mapToInt(Card::rankValue)
                  .sum();

          boolean hasAce = hand
                  .stream()
                  .anyMatch(card -> card.rankValue() == 1);

          if (hasAce && handValue < 12) {
              handValue += 10;
          }

          return handValue;
      }
      ```

21. **Implement Player Input with Scanner:**
    - Use the `Scanner` class for player input.
    - Example:
      ```java
      private String inputFromPlayer() {
          System.out.println("[H]it or [S]tand?");
          Scanner scanner = new Scanner(System.in);
          return scanner.nextLine();
      }
      ```

22. **Display Game State:**
    - Add methods `displayGameState()` and `displayFinalGameState()`.
    - Use `Ansi` for colored output and card display.
    - Example:
      ```java
      private void displayGameState() {
          System.out.print(ansi().eraseScreen().cursor(1, 1));
          System.out.println("Dealer has: ");
          System.out.println(dealerHand.get(0).display());

          displayBackOfCard();

          System.out.println();
          System.out.println("Player has: ");
          displayHand(playerHand);
          System.out.println(" (" + handValueOf(playerHand) + ")");
      }

      private void displayFinalGameState() {
          System.out.print(ansi().eraseScreen().cursor(1, 1));
          System.out.println("Dealer has: ");
          displayHand(dealerHand);
          System.out.println(" (" + handValueOf(dealerHand) + ")");

          System.out.println();
          System.out.println("Player has: ");
          displayHand(playerHand);
          System.out.println(" (" + handValueOf(playerHand) + ")");
      }
      ```

23. **Implement Dealer Logic:**
    - Automate dealer decisions: draw cards until hand value is at least 17.

### 7. Console Graphics with Ansi

24. **Use `Ansi` for Colors and Effects:**
    - Use `Ansi` methods to enhance output:
      - **Set text color:**
        ```java
        Ansi.ansi().fg(Ansi.Color.RED).a("Text in red").reset();
        ```
      - **Set background color:**
        ```java
        Ansi.ansi().bg(Ansi.Color.BLUE).a("Text with blue background").reset();
        ```
      - **Clear screen and position cursor:**
        ```java
        Ansi.ansi().eraseScreen().cursor(1, 1);
        ```

25. **Install and Uninstall Ansi Console:**
    - At the start of your program, use:
      ```java
      AnsiConsole.systemInstall();
      ```
    - To uninstall (typically at the end):
      ```java
      AnsiConsole.systemUninstall();
      ```

### 8. Use Java Collections

26. **Utilize `Collectors` for Display:**
    - Use `Collectors.joining()` to concatenate card displays.
    - Example:
      ```java
      private void displayHand(List<Card> hand) {
          System.out.println(hand.stream()
                                 .map(Card::display)
                                 .collect(Collectors.joining(
                                         ansi().cursorUp(6).cursorRight(1).toString())));
      }
      ```

### 9. Additional Features

27. **Implement Reshuffle Mechanism:**
    - Optionally reshuffle the deck when low on cards.

28. **Add Replay Functionality:**
    - Allow the player to replay or reset the game state.

29. **Enhance User Interface:**
    - Use ASCII art and `Ansi` for improved visuals.

### 10. Packaging and Distribution

30. **Package the Application:**
    - Ensure all source files are in the correct package structure.
    - Use your IDE to compile and export the project as a JAR file for distribution.

## Additional Tips for Students

- **Understand Each Step:** Before proceeding to the next step, ensure you understand the concepts being implemented.
- **Debugging Tools:** Use your IDE's debugging tools to help troubleshoot issues.

