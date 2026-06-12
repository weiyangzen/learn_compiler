# Research: sources/linux/arch/m68k/include/asm/mac_asc.h

## Purpose
Defines register offsets and control bits for the Apple Sound Chip used on classic Macintosh m68k systems.

## Important APIs/Data Structures
- Publishes offsets like `ASC_BUF_BASE`, `ASC_CONTROL`, `ASC_ENABLE`, `ASC_MODE`, `ASC_VOLUME`, and the `ASC_FREQ(chan, byte)` helper.
- Exposes enable/mode bits such as `ASC_ENABLE_SAMPLE` and `ASC_MODE_SAMPLE`.

## Control Flow
- Declarative only; sound drivers use the offsets to program sample buffers, playback mode, channel frequency bytes, and volume.

## Dependencies
- Assumes a separately mapped ASC base address supplied by Macintosh platform code.

## Integration Points
- Used by Macintosh audio support that talks directly to ASC MMIO space.

## Risks
- The header provides offsets but no typed structure, so callers must get access widths and base-address arithmetic right themselves.
- Sparse documentation such as the `ASC_CHAN` comment indicates incomplete hardware understanding.

## Test/Build Signals
- Build signal is successful inclusion by Mac sound code.
- Runtime validation includes sample playback, frequency programming, and volume control behavior.
