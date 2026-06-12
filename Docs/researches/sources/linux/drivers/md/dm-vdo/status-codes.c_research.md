# Research: sources/linux/drivers/md/dm-vdo/status-codes.c

## Purpose
`status-codes.c` defines VDO-specific status metadata and converts VDO/UDS/internal errors into kernel-style negative errno values. It centralizes how named VDO errors are registered and how they are reported to the OS.

## Important APIs/Data Structures
`vdo_status_list[]` maps each VDO status enum value to a symbolic name and human-readable message. `vdo_register_status_codes()` registers the status block with the UDS error subsystem. `vdo_status_to_errno()` accepts success, negative errno, positive errno, UDS errors, or VDO status codes and returns a negative errno suitable for kernel callers.

## Control Flow
Registration first uses `BUILD_BUG_ON()` to assert that the enum range size matches `vdo_status_list[]`, then calls `uds_register_error_block()`. Error conversion returns zero/negative inputs unchanged, maps positive values below 1024 to `-error`, handles selected VDO codes explicitly (`VDO_BAD_CONFIGURATION` to `-EINVAL`, `VDO_NO_SPACE` to `-ENOSPC`, `VDO_READ_ONLY` to `-EIO`), and logs unknown internal statuses before mapping them to `-EIO`.

## Dependencies
The file includes `status-codes.h`, `errors.h`, `logger.h`, `permassert.h`, and `thread-utils.h`. It relies on UDS error registration/string helpers and kernel errno constants.

## Integration Points
VDO initialization should call `vdo_register_status_codes()` before status strings are needed. Device-mapper or kernel boundary paths call `vdo_status_to_errno()` when returning failures to the OS. Logging of unknown mappings uses the UDS string conversion functions to preserve diagnostic detail.

## Risks
The array must stay exactly aligned with `enum vdo_status_codes`; otherwise error names/messages drift. Collapsing many internal failures to `-EIO` is intentional but loses specificity at the OS boundary. Adding new VDO statuses may require explicit conversion if callers depend on a specific errno.

## Test/Build Signals
`BUILD_BUG_ON()` catches enum/list count mismatches at compile time. Unit tests should verify registration range arguments and conversion for success, negative errno, positive errno, `VDO_BAD_CONFIGURATION`, `VDO_NO_SPACE`, `VDO_READ_ONLY`, and a generic VDO status.
