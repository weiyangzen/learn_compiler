# Research: sources/linux/sound/pci/ctxfi/ct20k1reg.h

## Purpose

`ct20k1reg.h` defines the 20K1 X-Fi register address map used by the 20K1 hardware backend. It names DSP memory windows, transport registers, SRC registers, mixer registers, DAIO/SPDIF/I2S registers, timer/interrupt registers, GPIO, PLL, and PCI-facing control blocks.

## Important APIs and Data Structures

- DSP regions include X/Y RAM, microcode RAM, DSP local registers, interrupt control, DMA registers, and per-DSP ring/parameter maps.
- Transport and virtual memory registers include page-table physical address registers, transport queues, and transport control/status.
- SRC constants include channel control, current/start/loop addresses, coefficient/filter/z-buffer regions, enable/status registers, and input mapper registers.
- Mixer constants include AMOP/PMOP, current/target parameter regions, sample-rate parameter regions, and parameter ring aliases.
- DAIO constants include `DAOIMAP`, AC97/I2S/SPDIF output/input channel status and control, sample-rate tracker registers, and timer/interrupt registers.
- `I2SA_L` through `I2SD_R` define I2S slot indexes consumed by hardware programming.

## Control Flow

This header has no runtime control flow. Its constants are used as register offsets by `cthw20k1.c` when read/write helpers select a register index through the 20K1 indexed I/O port pair.

## Dependencies

The header depends only on preprocessor inclusion. It is chip-specific and should be used with the 20K1 backend, not the 20K2 backend, whose register map differs.

## Integration Points

`cthw20k1.c` includes this file and uses its addresses for SRC commit writes, AMIXER programming, DAIO enable/disable, PLL setup, GPIO, interrupts, transport setup, and card initialization.

## Risks

Register address mistakes directly misprogram hardware. The file contains duplicate names and at least one suspicious copied endpoint value in the DSP region map, so consumers should avoid deriving new behavior from the map without validating against hardware documentation. Since these are raw offsets, there is no type safety around selecting the correct register block.

## Test and Build Signals

Build signals are successful preprocessing of `cthw20k1.c`. Runtime signals include correct 20K1 card initialization, working PLL/transport/SRC/mixer/DAIO operations, timer interrupts, and absence of register-access hangs during probe and stream start.
