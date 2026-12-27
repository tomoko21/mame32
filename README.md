![MAME32 0.36 beta 16 for modern Windows](.github/imagenes/portada.png)

The classic MAME32 from 2000, with several fixes by Tomás Peruzzo so it runs well on today's Windows. There is nothing to install: just download it, extract it and open it.

## Download and run

1. Download [**MAME32-0.36b16.zip**](https://github.com/tomoko21/mame32/releases/download/v0.36b16/MAME32-0.36b16.zip).
2. Extract the ZIP to a folder.
3. Put your games in the `roms` folder, without unzipping them.
4. Open `mame32.exe` and double-click a game.

![MAME32 window showing the game list](.github/imagenes/programa.png)

## Fixed issues

MAME32 dates from 2000 and had several problems on modern versions of Windows. This is what was fixed:

- **It froze when you returned to the game.** If you pressed the Windows key in full screen and then went back, the picture came back striped or black, or the error `Blt failed: DDERR_UNSUPPORTED` appeared. Windows left the screen in 32-bit color while MAME32 kept drawing in 8-bit. Now it restores the resolution and colors, and the game continues.
- **Properties and Default Options could not be opened.** These are the windows for each game's settings and the general options. Now both open correctly.
- **Games looked stretched on widescreen monitors.** Now they keep their original proportions: 4:3, or 3:4 for vertical games.
- **Scanlines were turned off when the picture was enlarged.** Now they also work with the enlarged picture.
- **Another program that had stopped responding could keep a game from starting.** MAME32 tells every open window that a game is about to start, and it used to wait for each one to answer. Now it skips the ones that don't respond.
- **MAME32 stayed open in the background if you closed a paused game.** Now it closes completely.

## Folders

They are already created and empty. You only need `roms` to play.

| Folder | What goes in it |
|---|---|
| `roms` | Your games, as ZIP files |
| `samples` | Extra sounds used by some games |
| `images`, `flyers`, `cabinets`, `icons` | Screenshots, flyers, cabinet photos and icons for the list |
| `artwork` | Backdrops and bezels |
| `cfg`, `hi`, `nvram`, `memcard`, `inp` | What MAME32 saves on its own: settings, high scores, memory data and recorded games |

## License

This is a modified version of MAME32 0.36 beta 16. **It is not an official release from the MAME team.**

MAME is Copyright (C) 1997-2000 by Nicola Salmoria and the MAME team, and MAME32 is Copyright (C) 1997-2000 by the MAME32 team. It is free and may not be sold. The full license is in [readme.txt](readme.txt), and the licenses for the sound libraries are in [midas.txt](midas.txt) and [seal.txt](seal.txt).
