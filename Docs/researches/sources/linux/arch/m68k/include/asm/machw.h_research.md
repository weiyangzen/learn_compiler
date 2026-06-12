# Research: sources/linux/arch/m68k/include/asm/machw.h

## Purpose
Defines the fixed video-memory mapping constants used by Macintosh-specific low-level code.

## Important APIs/Data Structures
- Exposes `VIDEOMEMBASE`, `VIDEOMEMSIZE`, and `VIDEOMEMMASK`.

## Control Flow
- No executable logic; consumers use the constants to interpret or create the early video-memory mapping mentioned in the comment.

## Dependencies
- Assumes `head.S` has mapped the video buffer to `VIDEOMEMBASE`.

## Integration Points
- Used by early Macintosh frame-buffer or boot-console code that needs the fixed virtual video aperture.

## Risks
- The constants encode a global mapping assumption; if early boot changes the mapping, all users become wrong together.

## Test/Build Signals
- Build signal is successful inclusion by Mac video code.
- Runtime validation is visible through early frame-buffer access and boot console output on Mac68k.
