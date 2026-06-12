# Research: sources/linux/sound/pci/ctxfi/ct20k2reg.h

## Purpose

`ct20k2reg.h` defines the 20K2 X-Fi register address map for timer, I2C, global control, PLL, SRC, GPIO, virtual memory, transport, audio I/O, and mixer blocks.

## Important APIs and Data Structures

- Timer and interrupt offsets include `WC`, `TIMR`, `GIP`, and `GIE`, with `TIMR_IE` and `TIMR_IP` bits.
- I2C offsets include address, write data, read data, status, and lock registers.
- PLL and global control offsets include `GLOBAL_CNTL_GCTL`, `PLL_CTL`, `PLL_STAT`, and `PLL_ENB`.
- SRC offsets use per-channel formulas based on `SRC_CTL`, `SRC_CCR`, `SRC_IMAP`, `SRC_CA`, `SRC_CF`, `SRC_SA`, `SRC_LA`, coefficient, enable, and z-buffer registers.
- Audio I/O offsets define AIM, TX/RX controls, channel status, sample-rate tracker control, and clock registers.
- Mixer offsets define AMOP/PMOP and parameter ring register bases for 20K2.

## Control Flow

The header contains register constants only. The 20K2 backend uses these offsets when programming hardware through its read/write accessors.

## Dependencies

This header is independent at the C level but semantically depends on the 20K2 hardware layout. It should not be mixed with 20K1 register programming.

## Integration Points

The Makefile links `cthw20k2.o`, which is expected to include this header for 20K2-specific register access. The generic `cthardware.h` method table hides these offsets from higher layers such as `ctatc.c`, `ctamixer.c`, and `ctdaio.c`.

## Risks

All values are raw offsets without validation. A wrong constant can silently affect unrelated hardware blocks. Because the 20K2 map is not layout-compatible with 20K1, incorrect backend selection in `create_hw_obj()` would cause severe misprogramming.

## Test and Build Signals

Build signals are successful 20K2 backend compilation. Runtime signals include successful probe of 20K2 models, working timer interrupts, SRC/mixer programming, DAIO routing, and correct PLL and transport setup.
