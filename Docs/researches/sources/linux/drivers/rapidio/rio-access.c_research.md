# Research: sources/linux/drivers/rapidio/rio-access.c

## Purpose
This file provides exported RapidIO configuration-space and doorbell access wrappers. It centralizes alignment checks for 8-, 16-, and 32-bit local and remote maintenance operations, then dispatches to the low-level operations supplied by each `struct rio_mport`.

## Important APIs and Data Structures
- Alignment macros `RIO_8_BAD`, `RIO_16_BAD`, and `RIO_32_BAD` validate offsets for access size.
- `RIO_LOP_READ` and `RIO_LOP_WRITE` generate `__rio_local_read_config_{8,16,32}` and `__rio_local_write_config_{8,16,32}`.
- `RIO_OP_READ` and `RIO_OP_WRITE` generate `rio_mport_read_config_{8,16,32}` and `rio_mport_write_config_{8,16,32}`.
- `rio_mport_send_doorbell()` wraps `mport->ops->dsend()`.
- All generated helpers are exported with `EXPORT_SYMBOL_GPL`.

## Control Flow
Each generated read helper initializes a 32-bit temporary, rejects misaligned offsets with `RIO_BAD_SIZE`, calls the matching mport operation with the requested byte length, casts the returned data to the caller's type, and returns the low-level result. Each write helper rejects misalignment and calls the low-level write operation. Local access uses `mport->ops->lcread/lcwrite` with `mport->id`; remote access uses `mport->ops->cread/cwrite` with destination ID and hopcount. Doorbell send directly calls `mport->ops->dsend()`.

## Dependencies
The file depends on `linux/rio.h`, `linux/rio_drv.h`, module exports, and correctly initialized `struct rio_mport` operation tables. It does not validate whether individual function pointers are present; callers and mport registration must ensure the operations exist.

## Integration Points
These wrappers are used by RapidIO core code, mport cdev maintenance IOCTLs, enumeration/discovery code, and device drivers that need config-space access. Hardware drivers such as Tsi721 provide the low-level implementations through `struct rio_ops`.

## Risks
- The wrappers dereference `mport->ops` and specific function pointers without NULL checks.
- Remote helpers always pass `mport->id` as the source/index argument, so hardware drivers must interpret that consistently.
- Only alignment is checked here; bounds checking is left to callers or hardware-specific operations.
- All read sizes move through a 32-bit temporary, so low-level operations must return data in the expected low bits for 8- and 16-bit reads.

## Test and Build Signals
Build signals are exported GPL symbols resolving for RapidIO users. Unit or integration tests should cover misaligned offsets returning `RIO_BAD_SIZE`, correct length arguments for 1/2/4 byte accesses, local versus remote dispatch, propagation of low-level errors, and doorbell dispatch through a test mport operation table.
