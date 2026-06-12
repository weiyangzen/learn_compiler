# Research: sources/linux/drivers/gpu/drm/gma500/psb_reg.h

## Purpose

This header defines Poulsbo/SGX and 2D engine register offsets, event bits, MMU fault fields, blit command block encodings, surface formats, ROP codes, scheduler constants, and power-management register constants used by the gma500 driver.

## Important APIs/Data Structures

- SGX core/control registers include `PSB_CR_CLKGATECTL`, `PSB_CR_CORE_ID`, `PSB_CR_SOFT_RESET`, event status/enable/clear registers, BIF control/fault registers, and 2D blit status.
- Event bits such as `_PSB_CE_TWOD_COMPLETE` and `_PSB_CE2_BIF_REQUESTER_FAULT` are used by interrupt code to report completion and MMU faults.
- BIF fault masks (`_PSB_CBI_STAT_*`) identify page fault versus protection fault and the requestor block.
- 2D block header constants (`PSB_2D_*_BH`) and field masks describe the hardware command stream for clipping, patterns, control, blits, surfaces, palettes, and flushes.
- Format constants define supported source, destination, and pattern surface encodings, while ROP constants describe common raster operations.
- Power-management constants name PUNIT/APM registers and power gate masks for graphics, display, video encode/decode, and GL3.

## Control Flow

This file has no executable control flow. Runtime code consumes these constants when reading SGX status, clearing events, constructing 2D command buffers, decoding MMU faults, or managing power gates. Interrupt code reads status fields, logs requester bits, then writes clear registers using constants from this header.

## Dependencies

The header is standalone at the preprocessor level. It is intended to be used with gma500 SGX register accessors such as `PSB_RSGX32()` and `PSB_WSGX32()` and with command-buffer code that understands the Poulsbo 2D engine protocol.

## Integration Points

- `psb_irq.c` uses event and BIF fault definitions for SGX interrupt handling.
- 2D acceleration code in the gma500 driver family uses the blit block, surface, and ROP definitions to build hardware commands.
- Power-management code uses PUNIT/APM register and mask constants when bringing graphics/display islands up and down.

## Risks

- The header contains duplicated definitions for some constants, which makes maintenance error-prone if one duplicate is changed without the other.
- Command block masks and shifts directly encode hardware packet layouts; off-by-one shifts can corrupt command buffers.
- MMU fault bits are diagnostic only unless paired with correct clear/reset handling; using them incorrectly can leave fault interrupts stuck.
- Power gate constants are platform-specific and can be unsafe if applied to the wrong hardware revision.

## Test/Build Signals

- Build signal: SGX interrupt and 2D command code compiles against the named constants.
- Runtime signal: SGX fault logging identifies correct requesters, 2D completion interrupts clear, and accelerated blits or power transitions do not hang.
- Debug signal: recurring BIF faults, uncleared SGX events, or malformed 2D operations indicate incorrect use of these register definitions.
