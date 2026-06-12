# Research: sources/linux/sound/ppc/awacs.h

## Purpose
This header defines the AWACS/Screamer MMIO register layout and bit masks shared by the common PMAC code and AWACS/Burgundy codec implementations.

## Important APIs/Data Structures
- `struct awacs_regs` maps the audio control, codec control/status, clipping count, and byte-swap registers.
- Control register masks cover subframe selection, rate, error/port-change status, and interrupt enable bits.
- Codec control masks encode extended command address/data fields and register busy state.
- Address and field macros describe mux, gain, mute, sample-rate, output volume, Screamer mic boost, status/sense bits, clipping counters, and DBDMA status bits.
- Rate constants map PMAC rate indices to hardware control-register values.

## Control Flow
This header has no runtime flow. Its masks are consumed by code that writes AWACS control and codec registers, decodes headphone/line/mic sense bits, and interprets DBDMA status.

## Dependencies
It is self-contained but assumes Linux integer/MMIO users include it through `pmac.h` or codec C files. It is tied to AWACS/Screamer hardware register semantics.

## Integration Points
`pmac.h` includes this header so `struct snd_pmac` can hold `volatile struct awacs_regs __iomem *awacs`. `pmac.c`, `awacs.c`, and `burgundy.c` use these masks for PCM format/rate selection, control IRQ handling, codec communication, and automute.

## Risks
Bit-mask errors propagate broadly: rate selection, mute state, byte order, and jack detection all depend on these definitions. The header mixes AWACS, Screamer, and DBDMA-related constants, so future changes should confirm the target model before reusing a macro.

## Test/Build Signals
Build signals are successful compilation of `pmac.c`, `awacs.c`, and `burgundy.c`. Runtime validation includes correct sample-rate programming, control IRQ clearing, jack sense detection, and endian behavior for S16_LE versus S16_BE playback/capture.
