# Research: sources/linux/sound/pci/aw2/aw2-tsl.c

## Purpose
`aw2-tsl.c` defines SAA7146 timeslot list (TSL) bit constants and the TSL programming tables used by Audiowerk2 setup. It maps audio serial data lines and word-select timing for analog/digital input and output paths.

## Important APIs/Data Structures
The file defines TSL bit masks such as `TSL_WS0` through `TSL_WS4`, A1/A2 disable and serial data flags, bit-select fields, data-output-delay flags, and `TSL_EOS`. It provides two static arrays, `tsl1[8]` and `tsl2[8]`, each containing eight timeslot descriptors.

## Control Flow
There is no runtime control flow inside this file. `aw2-saa7146.c` includes it directly and writes `tsl1[i]` to `TSL1 + i * 4` and `tsl2[i]` to `TSL2 + i * 4` during hardware setup.

## Dependencies
The file is intended to be included by `aw2-saa7146.c`, which supplies register definitions and the write loop. It has no standalone includes.

## Integration Points
`snd_aw2_saa7146_setup` uses these tables after configuring `ACON1`/`ACON2`, audio pins, and interrupts. The comments document Audiowerk8 timing, but the same data drives the Audiowerk2 driver's SAA7146 port setup.

## Risks
The timing tables are hard-coded and opaque. If the SAA7146 audio port setup changes, TSL entries must remain synchronized with WS pin direction and A1/A2 stream mapping. Direct inclusion means adding external definitions would risk duplicate symbols.

## Test/Build Signals
Build signals include successful compilation of `aw2-saa7146.c` without separate `aw2-tsl.o`. Runtime signals include valid playback/capture channel alignment, no swapped or silent channels, and no need to rewrite TSL tables after setup.
