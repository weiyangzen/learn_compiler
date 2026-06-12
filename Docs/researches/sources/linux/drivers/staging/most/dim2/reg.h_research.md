# Research: sources/linux/drivers/staging/most/dim2/reg.h

## Purpose
This header defines the DIM2 OS62420 register layout and bitfield constants used by the DIM2 HAL.

## Important APIs and Data Structures
`struct dim2_regs` maps the MMIO register block, including MediaLB control/status, host control/error/buffer registers, MDAT/MDWE/MCTL/MADR control-table access, and AHB control/status/mask registers. `DIM2_MASK()` builds field masks. The enums define bit positions and masks for MLBC0, MIEN, MLBC1, ACTL, HCTL, CDT, ADT, and CAT fields.

## Control Flow
There is no executable flow. `hal.c` reads and writes the register structure and composes field values from the enums to initialize MediaLB, configure channels, service interrupts, and access CT RAM.

## Dependencies
The file depends only on Linux integer types. Its consumers must use proper MMIO accessors for the `__iomem` register base.

## Integration Points
`hal.h` includes this header to type the `dim_startup()` register base. `hal.c` relies on the bitfield constants for all hardware table configuration and interrupt/status handling.

## Risks
The structure assumes 32-bit register spacing and reserved gaps that must match the hardware manual. Incorrect reserved sizes shift later registers and would make all MMIO access wrong. Field constants are hardware-specific, so reusing the HAL for a different DIM revision requires validation.

## Test and Build Signals
Build signals include successful compilation of `hal.c` register accesses against `struct dim2_regs`. Runtime signals include DIM startup changing MLBC/ACTL/HCTL state as expected, interrupts matching MIEN/ACSR masks, and channel tables producing valid data movement.
