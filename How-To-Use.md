In order to use this in its current state, you need some to have some knowledge of programming, specifically with Java. There is no official build for this project yet, so you will need to use it in a development environment.

1. Clone the repository

```bash
git clone https://github.com/triippz-tech/JYTB
```

2. Import into the editor of your choice (IntelliJ, Eclipse, etc.)

3. Create a Run/Debug configuration (no arguments) to run within editor or use maven

```bash
mvn compile
```

```bash
mvn exec:java -Dexec.mainClass="com.triippztech.app.App"
```

4. Enter the URL of the YouTube Video to be "viewed"

5. Enter your API key for [Pub Proxy](https://pubproxy.com). This is the only provider for proxy IP's as of now. It costs $12 a month.

6. Choose the driver you wish to use

7. Specify how long you would like the bot to "watch" the video for

8. Specify how many workers (threads) you would like to run

The bot(s) will now run indefinitely until an error or the break key has been hit.
