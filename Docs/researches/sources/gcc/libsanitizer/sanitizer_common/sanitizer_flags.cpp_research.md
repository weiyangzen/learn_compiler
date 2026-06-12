# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_flags.cpp

## Purpose
This file owns the shared sanitizer `CommonFlags` instance, populates it from the macro table in `sanitizer_flags.inc`, supports include-file flags, and performs common post-parse initialization.

## Important APIs/Data Structures
- Global `CommonFlags common_flags_dont_use`
- `CommonFlags::SetDefaults` and `CopyFrom`
- `SubstituteForFlagValue`
- `FlagHandlerInclude`
- `RegisterIncludeFlags`, `RegisterCommonFlags`, `InitializeCommonFlags`

## Control Flow
- `SetDefaults` expands `sanitizer_flags.inc` with `COMMON_FLAG(Name = DefaultValue)`
- `CopyFrom` bulk-copies the whole struct
- `SubstituteForFlagValue` scans strings and expands `%b` (binary basename), `%p` (pid), and `%d` (binary directory)
- `FlagHandlerInclude::Parse` optionally performs substitution, then asks `FlagParser` to parse the referenced file
- `RegisterCommonFlags` walks the macro table and registers every field
- `InitializeCommonFlags` turns on coverage when `html_cov_report` is requested, sets verbosity, and calls the platform hook

## Dependencies
- `sanitizer_flag_parser.h` for handler registration
- `sanitizer_libc.h` for string/memory helpers
- `sanitizer_linux.h` and `sanitizer_list.h` for process-name/path helpers used by substitutions

## Integration Points
This is the central bridge between the declarative flag list in `sanitizer_flags.inc` and the startup parser. Every sanitizer sharing `CommonFlags` relies on this file to establish defaults and apply configuration.

## Risks
- `CopyFrom` copies the struct byte-for-byte, so ownership semantics for pointer fields remain shallow.
- Include processing can recurse into arbitrary config files; correctness depends on `FlagParser` state preservation.

## Test/Build Signals
- The `COMMON_FLAG` include pattern gives a strong build-time signal: changing the flag table changes the struct layout, defaulting logic, and registration together.
- `InitializeCommonFlags` contains explicit behavior coupling, e.g. `html_cov_report` forcing `coverage`.
