# Research: sources/linux/sound/arm/aaci.h

## Purpose
`aaci.h` defines register offsets, bit fields, and private runtime structures for the ARM PrimeCell PL041 AACI ALSA driver.

## Important APIs/Data Structures
- Register offsets cover four channel blocks, slot registers, interrupt clear/status, main control, reset, sync, all-interrupts, flags, and data FIFOs.
- `CR_*` macros encode FIFO/channel control: FIFO enable, compact mode, sample size, AC97 slot enables, and channel enable.
- `SR_*`, `ISR_*`, `IE_*`, `SLFR_*`, `ICLR_*`, `MAINCR_*`, `RESET_NRST`, and `MAINFR_*` define status, interrupt, slot, clear, main-control, reset, and flag bits.
- `struct aaci_runtime` stores one playback or capture runtime: channel base, FIFO address, spinlock, AC97 PCM, control word, substream, period/buffer pointers, byte countdown, and FIFO transfer size.
- `struct aaci` stores the AMBA device, ALSA card, MMIO base, FIFO depth, open user count, mutexes, AC97 bus/codec, main control word, playback/capture runtimes, and PCM pointer.

## Control Flow
The header has no standalone flow. `aaci.c` uses the macros to reset the controller, select codecs, enable slots, manage FIFO interrupts, and read/write data. Runtime structures are filled during probe, updated during PCM open/params/prepare, and consumed in interrupt handlers.

## Dependencies
- AC97 slot numbering and ALSA structures used by the implementation.
- AMBA/MMIO code in `aaci.c`.
- ARM-specific PIO copy assumptions in the implementation make the header's FIFO layout architecture-sensitive.

## Integration Points
- The register map is the contract between `aaci.c` and PL041 hardware.
- `struct aaci_runtime` bridges ALSA PCM callbacks and the interrupt handler.
- `struct aaci` is allocated as ALSA card private data.

## Risks
- Duplicate-looking interrupt status/enable macro sets can be confusing; incorrect use could clear or enable the wrong event.
- Channel slot macros assume AC97 slot bit positions match PL041 control register layout.
- Runtime pointer fields are raw addresses into the ALSA buffer and must be kept consistent with period accounting.

## Test/Build Signals
- Compile coverage comes from `aaci.c`.
- Hardware validation includes correct reset, slot access, FIFO depth detection, and interrupt bit clearing.
- FIFO-depth values not divisible by 16 are rejected by the driver.
