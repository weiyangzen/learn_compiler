# Research: sources/linux/drivers/char/xilinx_hwicap/fifo_icap.h

## Purpose
Declares the public FIFO-backed HWICAP backend API used by the common frontend and companion source files.

## Important APIs/Data Structures
- `fifo_icap_get_configuration()` and `fifo_icap_set_configuration()`: exported read/write hooks for FIFO-backed hardware.
- `fifo_icap_get_status()`, `fifo_icap_reset()`, and `fifo_icap_flush_fifo()`: status and recovery hooks.
- Shared dependency on `struct hwicap_drvdata`.

## Control Flow
There is no runtime logic here. The header’s main function is to define the callable backend surface so `xilinx_hwicap.c` can populate `fifo_icap_config` and dispatch operations through function pointers.

## Dependencies
- Linux type/platform declarations and MMIO declarations.
- `xilinx_hwicap.h` for the common driver state and protocol constants.

## Integration Points
This header is the compilation boundary between the FIFO backend implementation and the common frontend. It also makes the optional `fifo_icap_flush_fifo()` helper available to any future caller in the subsystem.

## Risks
Any prototype drift would break the build or, worse, misdeclare function-pointer signatures in the config table. The presence of flush-specific functionality means callers must understand that not all backends expose identical recovery semantics beyond the common config hooks.

## Test/Build Signals
The main signals are compile-time: successful inclusion by both backend and frontend files, and clean assignment into `struct hwicap_driver_config`.
