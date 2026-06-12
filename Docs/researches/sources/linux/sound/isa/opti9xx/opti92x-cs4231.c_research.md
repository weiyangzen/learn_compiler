# Research: sources/linux/sound/isa/opti9xx/opti92x-cs4231.c

## Purpose
`opti92x-cs4231.c` is a wrapper that builds the shared OPTi92x implementation in CS4231 mode. It defines `CS4231` and includes `opti92x-ad1848.c`.

## Important APIs/Data Structures
The file declares no independent APIs or structures. Its important data point is the `CS4231` preprocessor symbol, which enables the second DMA parameter, CS4231 module description, CS4231/4248 fix configuration, WSS timer creation, and dual-DMA long-name formatting in the included implementation.

## Control Flow
Runtime control flow is entirely inherited from `opti92x-ad1848.c`: ISA/PnP detection, OPTi controller configuration, WSS codec creation, optional MPU/OPL creation, and module registration. The `CS4231` define selects the CS4231-specific branches during compilation.

## Dependencies
It depends on `opti92x-ad1848.c` remaining include-safe under the `CS4231` define and on the `opti9xx/Makefile` building this wrapper as `snd-opti92x-cs4231`.

## Integration Points
The generated module integrates with the same ALSA WSS, MPU-401, OPL3/OPL4, ISA, and PnP surfaces as the base driver, but with CS4231-specific timer and DMA handling.

## Risks
Any compile errors in the shared file under `CS4231` affect this module. Because this is textual inclusion rather than a shared library, symbol names and static state are per-module but source changes must remain valid across variants.

## Test/Build Signals
The main signal is successful build of `snd-opti92x-cs4231.o`. Runtime signals should match the shared driver plus CS4231 timer creation and valid separate `dma1`/`dma2` configuration.
