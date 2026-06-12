# Research: sources/linux/drivers/dpll/zl3073x/regs.h

## Purpose
This header is the hardware register catalog and bitfield definition set for the ZL3073x family. It encodes both register addresses and higher-level field meanings used throughout the driver.

## Important APIs/Data Structures
Important content includes hardware-size constants (`ZL3073X_MAX_CHANNELS`, `ZL3073X_NUM_REFS`, `ZL3073X_NUM_OUTS`, `ZL3073X_NUM_SYNTHS`), register-address encoding macros (`ZL_REG_IDX`, `ZL_REG`, `ZL_REG_*` extraction helpers), mailbox register definitions for refs/DPLLs/synths/outputs, raw HWREG access registers, flash-mode registers, and many field masks such as `ZL_DPLL_MODE_REFSEL_MODE`, `ZL_OUTPUT_MODE_SIGNAL_FORMAT`, `ZL_REF_SYNC_CTRL_MODE`, and `ZL_WRITE_FLASH_OP`.

## Control Flow
The header drives control flow indirectly by defining the register and field constants used in every mailbox transaction, state fetch, set operation, phase/frequency measurement, and flash command.

## Dependencies
It depends only on kernel bitfield/bit macros, but almost every driver file depends on it.

## Integration Points
All state modules, the core access layer, the flash path, and DPLL-mode logic consume these constants. The register-address encoding is especially important because `core.c` validates register index and size using the metadata embedded by these macros.

## Risks
This file is structurally critical: a wrong page, offset, size, or field mask silently breaks hardware access or semantic decoding across the driver. Because register constants are embedded in address-validation logic, errors can present either as rejected accesses or as subtly wrong values.

## Test/Build Signals
There are no direct tests here, so confidence comes from the entire driver functioning. Compile-time reuse is broad, and runtime failures often trace back to constants defined in this header.
