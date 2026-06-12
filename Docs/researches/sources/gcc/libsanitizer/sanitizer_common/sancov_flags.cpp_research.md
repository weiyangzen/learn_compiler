# Research: sources/gcc/libsanitizer/sanitizer_common/sancov_flags.cpp

## Purpose
This file implements runtime flag initialization for sanitizer coverage (`sancov`). It takes the macro-defined flag table, applies defaults, parses weak default options plus environment overrides, and reports unknown flags.

## Important APIs/data structures
- `SancovFlags sancov_flags_dont_use_directly` is the global mutable flag store.
- `SancovFlags::SetDefaults()` populates fields from `sancov_flags.inc`.
- `RegisterSancovFlags(...)` binds each flag to the generic `FlagParser`.
- Weak hook `__sancov_default_options()` gives embedders a compile/link-time customization point.

## Control flow
`InitializeSancovFlags()` is the main entry point: it resets defaults, constructs a `FlagParser`, registers all known flags, parses the weak default string, parses `SANCOV_OPTIONS`, reports unrecognized flags, and optionally prints help text.

## Dependencies
The file depends on `sancov_flags.h`, `sanitizer_flag_parser.h`, and `sanitizer_platform.h`.

## Integration points
This is the runtime setup path for sanitizer coverage and is compiled into `libsanitizer_common.la`. External runtimes or tests can influence it through the weak `__sancov_default_options` symbol and the `SANCOV_OPTIONS` environment variable.

## Risks
Flag parsing order matters: weak defaults are applied before environment overrides, and unknown options are only surfaced after both sources are parsed. The implementation assumes the macro table and parser registration remain synchronized.

## Test/build signals
The file is explicitly listed in the sanitizer-common Makefiles. Environment-based configuration and help-output behavior are the strongest runtime signals, so basic initialization tests should exercise both `__sancov_default_options` and `SANCOV_OPTIONS` parsing.
