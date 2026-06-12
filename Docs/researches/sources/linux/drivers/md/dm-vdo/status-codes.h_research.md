# Research: sources/linux/drivers/md/dm-vdo/status-codes.h

## Purpose
`status-codes.h` reserves a VDO error-code block after the UDS error range, defines all VDO-specific status codes, exposes their metadata table, and declares registration/conversion helpers.

## Important APIs/Data Structures
The header defines block-boundary constants `UDS_ERRORS_BLOCK_SIZE`, `VDO_ERRORS_BLOCK_START`, and `VDO_ERRORS_BLOCK_END`. `enum vdo_status_codes` starts at `VDO_STATUS_CODE_BASE` and includes errors for unsupported operations, range/configuration problems, reference-count failure, no space, corruption, read-only/shutdown states, journal overflow, invalid admin state, and related metadata issues. It declares `extern const struct error_info vdo_status_list[]`, `vdo_register_status_codes()`, and `vdo_status_to_errno()`.

## Control Flow
The header has no runtime flow, but its enum order controls `vdo_status_list[]` indexing in `status-codes.c`. `VDO_STATUS_CODE_LAST` marks the count of assigned VDO codes, while `VDO_STATUS_CODE_BLOCK_END` marks the reserved range end.

## Dependencies
It includes `errors.h` for UDS error-range constants and `struct error_info`. Kernel errno conversion happens in the `.c` file.

## Integration Points
All VDO subsystems use these symbolic codes as internal return values. The status registration path exports names/messages to the UDS error subsystem, and OS-facing code converts them through `vdo_status_to_errno()`.

## Risks
The status values are part of a shared error namespace. Reordering or inserting codes changes numeric meanings unless all consumers are version-aware. The list in `status-codes.c` must be updated in lockstep with this enum.

## Test/Build Signals
The compile-time count check in `status-codes.c` is the primary build signal. Tests should confirm new codes are registered, have names/messages, and map to appropriate errno values when needed.
