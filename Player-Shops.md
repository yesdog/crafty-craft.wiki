## Server Shops

If you want to create your own shop contact BrandonHyde in game.

Entity names can be found [Here](http://google.co.uk).

To get started place a chest underneath where you want your shop to be.

Stand on top of the chest and type ```/vshop create entityname shopname```

For example, ```/vshop create minecraft:villager Brandon's Store```

### Formatting your shop name

Your shop supports all formats and colours used in minecraft. For a detailed list [Click here](http://www.minecraftforum.net/forums/support/server-support/tutorials-and-faqs/1940467-bukkit-colour-codes)

Example, ```/vshop create minecraft:villager &b&lBrandon's Shop```

### How to add items

To add your first item hold the one you want to sell in your hand and type ```/vshop add buyprice sellprice ```

Make sure you are holding the correct amount of items, if you want to sell 3 at a time, hold three of the item.

If you would just like to sell items to players do ```/vshop add buyprice ~ ```

Example of selling 3 Golden Apples (Hold 3 golden apples in your hand to sell 3) ```/vshop add 500 ~```

Example of purchasing 3 Golden Apples from other players (They bring items, you pay them, Hold 3 apples to set it to 3) ```/vshop add ~ 1000```

### Setting Limits on what you sell

If you want to add a limit to how many of one thing you want to sell add ```/vshop add -l numbertolimit buyprice sellprice ```

Example of setting a limit of 100 ```/vshop add -l 100 ~ 500```
