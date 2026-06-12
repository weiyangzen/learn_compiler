# Research: sources/gcc/libsanitizer/sanitizer_common/sancov_flags.h

## Purpose
This header declares the flag structure and initialization API for sanitizer coverage runtime options. It exposes the small `sancov` flag surface while hiding the backing global behind an accessor.

## Important APIs/data structures
- `struct SancovFlags` expands its fields from `sancov_flags.inc`.
- `sancov_flags_dont_use_directly` is the global instance.
- `inline SancovFlags *sancov_flags()` is the supported accessor.
- `InitializeSancovFlags()` and weak `__sancov_default_options()` define the configuration interface.

## Control flow
The header has no active control flow, but it establishes the lifecycle expectation that callers obtain the singleton through `sancov_flags()` and initialize it through `InitializeSancovFlags()` before use.

## Dependencies
It includes `sanitizer_flag_parser.h` and `sanitizer_internal_defs.h`.

## Integration points
`sancov_flags.cpp` provides the implementation, and any sanitizer-coverage runtime code using `sancov` options includes this header. Because the global is exposed as a named symbol, other compilation units can inspect or mutate it after initialization.

## Risks
The name `sancov_flags_dont_use_directly` is advisory rather than enforced, so external code can still bypass the accessor and create initialization-order bugs. The header also couples the ABI layout of `SancovFlags` directly to the rows in `sancov_flags.inc`.

## Test/build signals
This is interface-only code, but it shows the full configuration surface available to runtime tests. Successful builds also depend on the include-time expansion of `sancov_flags.inc`, so flag-table changes must be validated against both header and implementation users.
