# MoneyMaker

A personal Discord bot for **MapleStory Classic World · Windia** that estimates the profit from buying an item and reselling it at its usual market price.

![Example MoneyMaker card for a clean Buck with a potential profit of 124,300 mesos before fees](opportunity.png)

*Illustrative example using rounded prices. This is a sample card, not a live listing.*

## How it works

1. A player runs `/meowdb pricecheck` in a private Discord server where Nia replies publicly within the channel.
2. MoneyMaker reads Nia’s reply in the configured channel and compares the lowest asking price with the usual price for the same item and condition. Clean and scrolled equipment are evaluated separately.
3. It posts an opportunity card only when the estimated return on the purchase price is **at least 10%**. Players can also use `/flip` for a private calculation with manually entered prices.

In the example, buying at 45,700 mesos and reselling at 170,000 would leave 124,300 mesos before fees. Dividing that profit by the purchase price gives a **271.99%** return.

The seller’s item may have different stats from the items behind the usual price. Players should check the equipment, remaining upgrade slots and availability before buying. All trades happen manually in the game.

## Data source and planned integration

Market data for the automatic cards comes from the [NiaDB Discord bot](https://meowdb.com/msclassic/discord-bot). Thanks to [NiaDB](https://meowdb.com/) for the community market data.

MoneyMaker currently runs locally and processes new Discord replies. It does not query NiaDB’s website or API directly. The project is active in a private server. This public repository documents the bot for review.

With approval under [NiaDB’s data reuse policy](https://meowdb.com/reuse), the planned read-only integration would compare active listings with historical prices and match equipment stats and upgrade slots. Where the listing identifies a shop, the card would show its seller, channel, Free Market room and coordinates if available. The integration would follow NiaDB’s request limits and attribution requirements.

MoneyMaker is a personal, non-commercial project. It is independent of NiaDB and Nexon.
