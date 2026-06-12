# Research: sources/linux/sound/ppc/burgundy.h

## Purpose
This header defines Burgundy codec register addresses, default values, output enable bits, headphone detection bits, and volume offset constants used by the Burgundy mixer implementation.

## Important APIs/Data Structures
- `MASK_ADDR_BURGUNDY_*` macros encode codec register addresses for input boost/select, gains, volumes, capture/output selects, master volume, output enables, attenuators, and host interface controls.
- `DEF_BURGUNDY_*` macros provide initialization defaults for source selection, gains, volumes, output routing, and attenuation.
- Output bit masks describe speaker, line-out, headphone, and internal output enable bits.
- Headphone detection masks distinguish PowerMac back-panel and iMac jack layouts.
- `BURGUNDY_VOLUME_OFFSET` maps user volume values to hardware attenuation encoding.

## Control Flow
There is no executable flow. `burgundy.c` uses these constants when initializing the codec and building ALSA control private values.

## Dependencies
The header is self-contained and is included by `burgundy.c` and `powermac.c`. It assumes the codec command format used by the AWACS transport layer, where addresses are shifted into the codec command word.

## Integration Points
`burgundy.c` depends on this header for every register access and for automute bit updates. `powermac.c` includes it as part of the PowerMac module's codec support context.

## Risks
Wrong defaults can leave outputs muted, too loud, or routed to the wrong destination. Headphone-detect bit mistakes break automute. The volume offset is central to ALSA-to-hardware conversion and must match Burgundy's minimum audible volume encoding.

## Test/Build Signals
Compile-time validation is successful Burgundy object build. Runtime validation includes sane default output levels, correct mixer control behavior, and matching automute behavior on iMac and non-iMac Burgundy machines.
