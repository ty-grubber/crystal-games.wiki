# Spectator Tracker Overview

Upon initializing the game, you'll be presented with a mostly blank screen showing the game name and a message saying that the game is waiting for players to join. Once any player connects to your game, the tracker will show. This tracker is a read-only tracker that is designed to show you all of the progress each connected player has made within their own tracker.

<img width="905" height="685" alt="image" src="https://github.com/user-attachments/assets/6d4c167f-97b7-4a39-8b49-c0c61dac08a3" />

## Similarities

This tracker has certain functionality that is the same as the Compact tracker and has the familiarity of the item order of the EmoTracker for Pokémon Crystal. This includes:
* Key Items showing in roughly the same layout as the EmoTracker, including lighting up when they have been found
* Region point values getting revealed as 9-pt items are placed and decreasing as items are placed within them
* The most recent region that was revealed by the player has its point value underlined

## Differences

There are a number of notable functionality differences, too.
* All regions are shrunk to just show their icon and how many points are left in the region (which is ?? if not known)
* A region lit with a green background is the current focused region. The current focused region shows all of its region details in a green-bordered box under the tracker. This section design and data mimics the design and data of the Compact Tracker (ie. it has region icon, points left, items found, and points found)
* Clicking any region in the tracker makes it become the current focused region
* Clicking any found item in the Item section will immediately cause the region that item was found in, to be the current focused region.

## Additional Players

This tracker is designed to only show two players at a time. If your game contains more than 2 players, a dropdown will appear under the trackers for each additional player connected to your game. Each dropdown has the following functionality:
* The dropdown shows the player's name, how many points they have left to find, and how many Revealed Regions are on their tracker (denoted with "RR")
* Clicking the dropdown offers the option to swap that player into the left tracker or the right tracker on the main view. The player being replaced will be represented by this dropdown.
