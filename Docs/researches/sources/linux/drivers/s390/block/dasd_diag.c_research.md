# Research: sources/linux/drivers/s390/block/dasd_diag.c

## Purpose

This file implements the DASD DIAG discipline for z/VM virtual DASD access using DIAG 0x250 block I/O. It provides device recognition, block-size probing, request construction, request start/termination, external interrupt handling, simple ERP reinitialization, geometry/info reporting, and module registration for the DIAG discipline.

The discipline is available only under z/VM and exposes asynchronous DIAG I/O through normal DASD request infrastructure.

## Important APIs/Data Structures

- `struct dasd_diag_private`: per-device DIAG state, including device characteristics, reusable DIAG I/O blocks, label block position, and CCW device ID.
- `struct dasd_diag_req`: DASD request payload containing a block count and flexible array of `struct dasd_diag_bio` descriptors.
- `struct dasd_discipline dasd_diag_discipline`: discipline callback table registered through `dasd_diag_discipline_pointer`.
- `__dia250()` and `dia250()`: low-level DIAG 0x250 invocation wrappers.
- `mdsk_init_io()` and `mdsk_term_io()`: initialize and terminate the DIAG block I/O environment for a given block size/offset.
- Main discipline callbacks include `dasd_diag_check_device()`, `dasd_start_diag()`, `dasd_diag_term_IO()`, `dasd_diag_build_cp()`, `dasd_diag_free_cp()`, `dasd_diag_fill_geometry()`, `dasd_diag_fill_info()`, and `dasd_diag_max_sectors()`.

## Control Flow

Module initialization verifies `machine_is_vm()`, converts the discipline EBCDIC name, registers the CP service external interrupt handler, and exposes the DIAG discipline pointer. Cleanup unregisters the interrupt and clears the pointer.

`dasd_diag_check_device()` allocates private and block structures, reads virtual device characteristics with DIAG 0x210, rejects unsupported virtual classes, terminates any existing I/O environment, probes block sizes from 512 bytes up to page size by reading the CMS label block, and initializes final block I/O. It sets device defaults, block count, block size, shift values, and read-only state when DIAG init returns read-only status.

`dasd_diag_build_cp()` converts a Linux block request into a `dasd_ccw_req` containing a `dasd_diag_req` and one `dasd_diag_bio` per device block. It validates read/write direction, full-block alignment, request sector-to-block mapping, failfast/no-retry flags, timeout, and request status.

`dasd_start_diag()` fills the reusable `dasd_diag_rw_io` block from the request, decrements retries, calls DIAG 0x250 with `RW_BIO`, and maps return codes. Synchronous success is marked `DASD_CQR_SUCCESS` and returns `-EACCES` to signal that only bottom-half scheduling is needed. Asynchronous start marks `DASD_CQR_IN_IO`. Other errors requeue the request, log, run DIAG ERP, and return I/O error.

`dasd_ext_handler()` receives CP service interrupts, extracts the interrupt parameter as a request pointer, validates the discipline magic, updates request status, optionally starts the next queued DIAG request for fast I/O, manages device timers, and schedules the DASD device bottom half. Error interrupts requeue the request and run DIAG ERP.

Termination calls end and reinitialize the DIAG I/O environment, marks the request clear-pending, records stop time, and schedules device processing. ERP is intentionally simple: `dasd_diag_erp()` terminates and reinitializes the environment, with special handling when access changes to read-only.

## Dependencies

- z/VM DIAG instructions and s390 external interrupt infrastructure.
- Structures and constants from `dasd_diag.h`.
- DASD core infrastructure from `dasd_int.h`: request allocation, device/block allocation, request status, scheduling, timers, failfast flags, and discipline registration pointer.
- Linux block APIs for request iteration, bio vectors, request direction, sector counts, and queue timeouts.
- VTOC/CMS label structures, EBCDIC conversion, TOD clock, jiffies, and kernel logging/debug counters.

## Integration Points

- Registered as the `DIAG` DASD discipline via `dasd_diag_discipline_pointer`.
- The DASD core calls the discipline callback table for device checking, request build/start/free, ERP, geometry, info, and path-event handling.
- External CP service interrupts are routed to `dasd_ext_handler()` and wake DASD bottom-half processing.
- `dasd_diag.h` defines the exact DIAG parameter-list ABI used by this file.
- The block layer supplies `struct request` objects that are translated into DIAG bio lists.

## Risks

- DIAG parameter lists are packed/aligned ABI structures. Layout or alignment mistakes can break hypervisor calls.
- The external interrupt parameter is treated as a request pointer; stale or invalid pointers would corrupt request handling.
- `dasd_diag_check_device()` probes block sizes destructively in the sense that it repeatedly initializes/terminates the I/O environment; failures must unwind private/block allocations correctly.
- Request construction assumes full-block-aligned segments and contiguous device-block counts. Miscalculation would produce wrong block numbers or count mismatches.
- The reusable `private->iob` is filled per started request, so queue serialization and locking around start/interrupt paths are important.
- DIAG mode is z/VM-only; module init explicitly rejects non-VM environments.

## Test/Build Signals

- Build coverage should include s390 DIAG, DASD core, block request iteration, and VTOC label definitions.
- Runtime initialization should log rejection outside z/VM and successful new-device geometry inside z/VM.
- Request-path tests should cover synchronous success, asynchronous completion, DIAG error return, retry exhaustion, terminate/reinit, read-only initialization, unsupported virtual classes, missing CMS label, and full-block alignment failures.
- Interrupt handling tests should verify unsolicited interrupts are ignored, clear-pending requests become cleared, next queued requests can be fast-started, and timers are set or cleared according to in-flight work.
