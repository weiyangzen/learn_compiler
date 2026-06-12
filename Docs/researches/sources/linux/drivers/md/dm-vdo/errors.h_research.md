# Research: sources/linux/drivers/md/dm-vdo/errors.h

## Purpose
`errors.h` defines the UDS status-code namespace and declares utilities for converting those statuses to human-readable text and kernel errno values.

## Important APIs/Data Structures
- `enum uds_status_codes` assigns `UDS_SUCCESS`, the `UDS_ERROR_CODE_BASE`, individual index/VDO statuses, `UDS_ERROR_CODE_LAST`, and reserved `UDS_ERROR_CODE_BLOCK_END`.
- `VDO_MAX_ERROR_NAME_SIZE` and `VDO_MAX_ERROR_MESSAGE_SIZE` size caller-provided buffers.
- `struct error_info` pairs symbolic status names with messages.
- APIs: `uds_string_error()`, `uds_string_error_name()`, `uds_status_to_errno()`, and `uds_register_error_block()`.

## Control Flow
This header does not implement logic, but it defines the contract used by implementation files: internal functions return `UDS_SUCCESS` or a positive UDS status; kernel-facing callers convert final positive statuses to negative errno with `uds_status_to_errno()`.

## Dependencies
It depends on Linux compiler and type declarations for `__must_check`, `size_t`, and fixed-width types. It is included by indexer and VDO modules that need uniform status handling.

## Integration Points
All listed indexer files use these status constants for allocation, corruption, overflow, and argument validation. `errors.c` is the direct implementation partner, and logging/assertion paths use the declarations to present diagnostics.

## Risks
- The error-code range is a stable ABI inside UDS/VDO; adding or reordering enum values can change meanings of persisted or logged statuses.
- New status codes need matching `error_info` entries and errno mapping where they cross kernel API boundaries.
- Some statuses such as `UDS_QUEUED` are not true failures, so callers must not blindly convert every nonzero value to a fatal error without understanding the contract.

## Test/Build Signals
Build coverage should ensure every declared API has a definition and every status used by indexer code is in this enum. Unit-style checks should verify that `UDS_ERROR_CODE_LAST` and the implementation table stay in sync.
