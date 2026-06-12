# Research: sources/linux/sound/pci/ctxfi/cthw20k1.c

## Purpose

`cthw20k1.c` implements the `struct hw` backend for Creative 20K1 X-Fi chips. It provides register access, control-block allocation and commit routines for SRC/SRCIMP/AMIXER/DAIO resources, timer/interrupt handling, PLL/transport/DAC/ADC initialization, UAA-to-X-Fi mode switching, suspend/resume, and object construction/destruction.

## Important APIs and Data Structures

- `struct hw20k1` embeds `struct hw` and owns separate spinlocks for 20K1 indexed registers and PCI-side indexed registers.
- SRC, SRC manager, SRCIMP, AMIXER, DAI, DAO, and DAIO manager control-block structs mirror hardware register fields and dirty flags.
- `src_commit_write()`, `amixer_commit_write()`, `dai_commit_write()`, `dao_commit_write()`, and `daio_mgr_commit_write()` write only dirty fields to hardware.
- `hw_read_20kx()`/`hw_write_20kx()` use the indexed register port pair at `io_base + 0x0/0x4`; `hw_read_pci()`/`hw_write_pci()` use `io_base + 0x10/0x14`.
- Card init helpers configure PLL, auto-init, transport page tables, DAIO, DAC, ADC, GPIO, SRC input from audio ring, IRQ, and bus mastering.
- `ct_20k1_interrupt()` reads `GIP`, invokes the registered callback, and acknowledges pending bits.
- `create_20k1_hw_obj()` and `destroy_20k1_hw_obj()` are the exported backend constructor/destructor.

## Control Flow

Creation allocates `hw20k1`, initializes locks, copies the `ct20k1_preset` method table, and returns the embedded `struct hw`. ATC calls `hw->card_init()`, which enables PCI, requests regions and IRQ, handles CTUAA mode switching, initializes PLL and auto-init, enables core audio blocks, clears interrupt state, programs GPIO by model, initializes transport VM page tables, DAIO, DAC, ADC, and SRC audio-ring input.

Resource managers allocate backend control blocks through `hw` callbacks. High-level setters update fields and dirty flags; commit callbacks translate resource indexes into register offsets from `ct20k1reg.h`. Timer callbacks program `GIE`, `TIMR`, and read `WC`. Suspend stops transport/PLL and optionally switches CTUAA back to UAA config space; resume reruns card initialization.

## Dependencies

The file depends on Linux PCI, I/O, delay, interrupt, allocation, spinlock APIs, `cthw20k1.h`, `cthardware.h`, and 20K1 register constants from `ct20k1reg.h`. It also uses generic `get_field()`/`set_field()` helpers from `cthardware.c`.

## Integration Points

`cthardware.c` selects this backend for `ATC20K1`. `ctatc.c` drives lifecycle and PM. `ctsrc`, `ctamixer`, `ctdaio`, and `cttimer` call its method-table operations to program resources. IRQ callbacks integrate with timer and ALSA stream notification paths through higher-level code.

## Risks

Hardware programming is highly order-sensitive: PLL, auto-init, transport, DAIO, DAC, and ADC setup must complete in sequence. Poll loops around PLL, auto-init, I2C, and SRC enable status can hang or delay if hardware misbehaves. DMA mask uses `BITS_PER_LONG` first and falls back to 32-bit without checking the fallback return. The source snapshot contains duplicated statements and brace anomalies in several functions, which is a direct compile-risk signal. Register access uses port I/O and assumes the selected BAR is correct, especially for CTUAA remapping.

## Test and Build Signals

Build signals are successful compilation with `ct20k1reg.h` and the generic hardware table. Runtime signals include successful 20K1 probe, IRQ allocation, PLL/auto-init success, working playback/capture resource commits, functional ADC source switching, timer interrupts, clean suspend/resume, and no I2C or PLL timeout alerts.
