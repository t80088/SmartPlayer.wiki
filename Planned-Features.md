# Ability to link songs together
* This ensures that, even when shuffling, the songs are always played one after the other. 
* This is used for songs that are split into multiple parts. 
* Ideally will also have a suggestion pane where it suggests songs to be linked together, (either by frequently linked together songs or usage of part 1, part 2, etc)

# Smart-Shuffle
* The biggest, and most unique, feature of the project. 
* Smart-Shuffle is like normal shuffle, but significantly more customization.

## List of Smart-Shuffle Options:

### Shuffle after every song
* This shuffles the entire playlist after each song has been played, and builds the queue based on that.
* Uses mergesort to randomly shuffle the playlist.
* By building the queue at the start it should make it less intensive on the phone's CPU. 

### Weighted Shuffle
* This gives songs with higher ratings (given by the user) higher chances to show back up in the queue. 
* This means that when building the queue songs with higher ratings can show up more than once. 
* When paired with Shuffle after every song, this feature will simply make higher rated songs show up significantly more frequently. 
* When on it's own, this feature will simply (when creating the queue) add more instances of higher rated songs, with adequate spacing. 

### No Repeat Artists
* This will ensure that (if possible) an artist is not played more than once in a row. 
* If it is not possible (artists songs > size/2) it will instead minimize the number of times an artist is played twice in a row. 

### No Repeat Albums
* This will ensure that (if possible) songs from one album are not played more than once in a row. 
* This should always be possible, except for in very rare cases. 

# Shuffle Albums
* This feature allows for users to shuffle by album, treating each album as though it were a song in a traditional playlist. 

# Shuffle Artist
* This feature allows for users to shuffle by artist, treating each artist as though it were a song in a traditional playlist. 

# More Features TBA