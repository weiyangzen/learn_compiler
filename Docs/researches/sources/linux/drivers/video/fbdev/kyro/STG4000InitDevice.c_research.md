# Research: sources/linux/drivers/video/fbdev/kyro/STG4000InitDevice.c

## Purpose

This file initializes low-level STG4000/Kyro device state. It programs SDRAM controller registers, computes PLL divider values, resets core blocks, and writes the core PLL mode through PCI configuration space.

## Important APIs/Data Structures

- `InitSDRAMRegisters()` selects SDRAM arbiter/config/refresh values from subsystem ID and revision ID, then returns a chip speed indicator.
- `ProgramClock()` searches PLL `F`, `R`, and output-divider values to approximate a requested clock within a tolerance.
- `SetCoreClockPLL()` is the public entry point used by the fbdev driver to mask interrupts, disable threads, reset blocks, initialize SDRAM, compute the PLL, and program core PLL registers.
- Reset bit macros define hardware reset domains such as DAC, 3D, TLB, SDRAM, VGA, TA, and register reset.

## Control Flow

`SetCoreClockPLL()` masks interrupts, clears thread enable bits, asserts reset combinations to bring down register/TA state, reads the PCI subsystem ID, and calls `InitSDRAMRegisters()`. If subsystem-derived memory parameters are invalid, it returns `-EINVAL`.

It then calls `ProgramClock(REF_FREQ, CORE_PLL_FREQ, ...)`, packs `P`, `F`, and `R` into the hardware PLL word, and writes low and high bytes through the PCI config register selected by `CorePllControl`. Busy-loop delays separate config writes. Finally it asserts the broad software reset mask and returns success.

`ProgramClock()` converts input units, iterates post dividers, pre-dividers, and feedback multipliers, filters candidates by VCO range and target tolerance, scores candidates, and returns the best actual clock plus divider outputs.

## Dependencies

The file includes kernel, errno, types, PCI, `STG4000Reg.h`, and `STG4000Interface.h`. It depends on `STG4000REG` register names, `STG_READ_REG`/`STG_WRITE_REG`, and bit macros from the register header.

## Integration Points

`fbdev.c` calls `SetCoreClockPLL()` during probe and removal. `STG4000Ramdac.c` also uses the exported `ProgramClock()` for pixel clock programming, making this file shared between core-clock and RAMDAC setup.

## Risks

PLL programming relies on timing-sensitive PCI config writes and crude busy-loop delays. Invalid subsystem ID decoding prevents initialization. Global `CorePllControl` assumes one control register value for all devices. Reset sequencing is hardware-specific and can leave the device unusable if changed incorrectly.

## Test/Build Signals

Build signals include successful linkage with `fbdev.c` and `STG4000Ramdac.c`. Runtime signals include successful Kyro probe, stable core clock, valid display mode programming after `SetCoreClockPLL()`, and absence of `-EINVAL` from invalid SDRAM subsystem decoding.
