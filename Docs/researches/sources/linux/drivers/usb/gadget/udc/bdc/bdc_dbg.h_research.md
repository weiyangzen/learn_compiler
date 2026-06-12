# Research: sources/linux/drivers/usb/gadget/udc/bdc/bdc_dbg.h

## Purpose
This header controls the BDC debug-helper interface and provides either real function declarations or no-op inline stubs depending on verbose gadget configuration.

## Important APIs and Data Structures
It exposes `bdc_dbg_bd_list()`, `bdc_dbg_srr()`, `bdc_dbg_regs()`, and `bdc_dump_epsts()` when `CONFIG_USB_GADGET_VERBOSE` is enabled. Without that option, matching static inline functions compile away calls from the rest of the driver.

## Control Flow
There is no runtime control flow beyond compile-time conditional selection. The preprocessor chooses either external debug functions or empty inlines.

## Dependencies
It includes `bdc.h` so `struct bdc` and `struct bdc_ep` are visible to prototypes and inline stubs.

## Integration Points
All BDC implementation files can call debug helpers unconditionally. The local Makefile mirrors this by linking `bdc_dbg.o` only when verbose gadget support is configured.

## Risks
The stubs must stay signature-compatible with `bdc_dbg.c`; otherwise non-verbose and verbose builds may diverge. Including `bdc.h` from this debug header also creates tight header coupling.

## Test and Build Signals
Both verbose and non-verbose BDC builds should succeed. Verbose builds resolve external symbols from `bdc_dbg.o`; non-verbose builds should not contain debug helper calls after optimization.
