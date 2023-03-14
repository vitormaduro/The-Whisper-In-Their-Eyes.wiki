These are all the commands implements thus far to be used when writing the script with Ink:

***

### Change background
**Syntax**: `change_bg <tag>`

Changes the background image to the one corresponding to the informed `tag`

***

### Start song
**Syntax**: `ost_on <tag>`

Starts playing the song corresponding to the informed `tag`

> Example: `>> ost_on croak` will start playing the song A Dying Man's Croak

***

### Stop song
**Syntax**: `ost_off`

Stops playing the current song (if any)

***

### Show character at position
**Syntax**: `sprite <characterId> <spriteId> <left | middle | right>`

Shows the sprite corresponding to the `spriteId` belonging to the character corresponding to the `characterId` at the defined position.

> Example: `>> sprite kaede smiling left` will show the `smiling` sprite from the character `kaede` at the left position

***

### Play Sound Effect
**Syntax**: `sfx <tag>`

Plays the sound effect corresponding to the informed `tag`

***

### Edit the Font
Godot has support for BBCode, a markup language used to edit parts of a text box. See [this link](https://docs.godotengine.org/en/stable/tutorials/ui/bbcode_in_richtextlabel.html) for a complete list of available options

***

### Clear All Text
**Syntax**: `clear_text`

Clears all text on-screen

***

### Clear All Sprites
**Syntax**: `clear_sprites`

Clears all sprites from the Stage