# Research: sources/linux/sound/pci/au88x0/au88x0_wt.h

## Purpose
`au88x0_wt.h` defines register addressing helpers and voice state for the Vortex wavetable engine. It is consumed by `au88x0_synth.c` and WT DMA paths in the core.

## Important APIs/Data Structures
The header defines `NR_WT_PB` as `0x20`, bank helpers `WT_BAR` and `WT_BANK`, bank register macros such as `WT_CTRL`, `WT_SRAMP`, `WT_DSREG`, `WT_MRAMP`, `WT_GMODE`, and `WT_ARAMP`, and voice register macros such as `WT_STEREO`, `WT_MUTE`, `WT_RUN`, `WT_PARM`, and `WT_DELAY`. `wt_voice_t` caches `parm0` through `parm3` plus an extra state field.

## Control Flow
The header has no runtime control flow. `au88x0_synth.c` uses these macros to compute MMIO offsets for bank initialization, voice parameter writes, stereo pairing, mixdown routing, and delay clearing.

## Dependencies
It depends on kernel integer typedefs such as `u32`. It is included after `au88x0.h` in `au88x0_synth.c`, so Vortex register access helpers are provided by the including source.

## Integration Points
WT PCM routing and initialization rely on these offsets matching the hardware layout. The `wt_voice_t` array stored in `vortex_t` is updated when WT voice parameters are programmed by `vortex_wt_allocroute`.

## Risks
The comments note unknown parameter fields and disabled enum documentation for generic register IDs. Macro arithmetic is dense and chip-bank dependent, so off-by-one or bank selection errors can target the wrong voice. Several WT features in the implementation are incomplete, increasing the risk of stale or misleading state fields.

## Test/Build Signals
Build validation is successful compilation of WT-enabled variants. Runtime validation requires WT bank writes to affect expected voices, stereo pairing to match channel count, and WT register reads/logs to show plausible `WT_GMODE` and `WT_PARM` values during `VORTEX_PCM_WT` setup.
