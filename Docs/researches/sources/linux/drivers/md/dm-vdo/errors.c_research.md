# Research: sources/linux/drivers/md/dm-vdo/errors.c

## Purpose
`errors.c` implements UDS/VDO error stringification and translation from internal UDS status codes to kernel errno values. It gives kernel logs readable names/messages for internal status codes and maps index-specific failures to caller-facing negative errno returns.

## Important APIs/Data Structures
- `message_table[]` maps common positive Linux errno values to stable text.
- `error_list[]` maps UDS internal status offsets to `struct error_info` names and descriptions.
- `struct error_block` describes a registered range of error codes.
- `registered_errors` contains the built-in UDS error range and capacity for additional blocks.
- Public APIs are `uds_string_error()`, `uds_string_error_name()`, `uds_status_to_errno()`, and the declared-but-not-shown `uds_register_error_block()`.

## Control Flow
String conversion normalizes negative errors to positive values, queries `get_error_info()`, and formats either a known block-specific name/message, an unknown code within a known block, or a system errno string. `uds_status_to_errno()` returns success and already-negative errno values unchanged, treats small positive values as userspace errno numbers, and maps selected UDS statuses to `-ENOENT`, `-EEXIST`, or `-EIO`, logging unexpected internal codes before returning `-EIO`.

## Dependencies
The implementation uses Linux errno/compiler definitions and local `logger.h`, `permassert.h`, and `string-utils.h`. Buffer formatting relies on `vdo_append_to_buffer()`, and unexpected status translation relies on `vdo_log_info()`.

## Integration Points
Indexer and VDO code can return UDS-specific statuses internally while block-device-facing paths use `uds_status_to_errno()` for kernel API boundaries. Logging paths use `uds_string_error()` and `uds_string_error_name()` to provide diagnostics without embedding status-code knowledge in each caller.

## Risks
- `registered_errors` is a static global table with a fixed maximum; registration must reject overlap/exhaustion correctly in the external registration function.
- Buffer handling depends on callers passing valid buffers and lengths; `uds_string_error()` returns `NULL` for a null buffer, but `uds_string_error_name()` does not perform the same null check.
- Unknown internal errors intentionally collapse to `-EIO`, which is safe for callers but can hide specificity unless logs are retained.

## Test/Build Signals
Tests should cover negative errno normalization, positive errno translation, known UDS name/message formatting, unknown values inside and outside registered ranges, too-small buffers, and the specific `uds_status_to_errno()` mappings for corrupt/missing/unclean/disabled index states. Build signals include no unresolved references to local logging and string helpers.
