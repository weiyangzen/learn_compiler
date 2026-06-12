# Research: sources/linux/drivers/md/dm-vdo/permassert.h

## Purpose
`permassert.h` defines VDO assertion macros that log invariant failures and return an error code rather than panicking. It also provides a helper to preserve `warn_unused_result` checking on conditional assertion expressions.

## Important APIs and Data Structures
- `STRINGIFY()` stringizes expressions for assertion messages.
- `vdo_must_use()` wraps an integer with `__must_check` so ignored `VDO_ASSERT()` results warn.
- `VDO_ASSERT(expr, ...)` logs and returns a must-use status.
- `VDO_ASSERT_LOG_ONLY(expr, ...)` logs and returns a status without requiring callers to use it.
- `vdo_assertion_failed()` is declared with printf-format checking.

## Control Flow
- Assertion macros evaluate the expression with `likely()`. Success returns `VDO_SUCCESS`; failure calls `vdo_assertion_failed()` with expression text, file, line, and caller message.
- Callers choose `VDO_ASSERT()` when failure should alter control flow and `VDO_ASSERT_LOG_ONLY()` for diagnostics.

## Dependencies
- Includes Linux compiler annotations and `errors.h` for `VDO_SUCCESS`.

## Integration Points
- Shared by allocation, maps, zones, packer, priority table, volume cache, and I/O submission code.
- Supports return-code-based kernel error handling style throughout VDO.

## Risks
- Log-only assertions can be ignored accidentally, leaving execution after an invariant failure.
- `VDO_ASSERT()` format arguments must match because failures are runtime-only paths but format checking helps at build time.

## Test/Build Signals
- Compile-time `__must_check` warnings are important for `VDO_ASSERT()`.
- Tests should verify success returns `VDO_SUCCESS` and failure calls the logger path with a stable error code.
