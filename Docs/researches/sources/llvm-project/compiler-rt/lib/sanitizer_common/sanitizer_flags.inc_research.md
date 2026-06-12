# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_flags.inc

## Purpose
`sanitizer_flags.inc` is the authoritative macro table for flags common to sanitizer runtimes. It is included multiple times with different `COMMON_FLAG` definitions to generate storage, defaults, registration, and documentation.

## Important APIs/Data Structures
The file does not declare functions directly. Each row has `COMMON_FLAG(Type, Name, DefaultValue, Description)` and covers symbolization, unwinding, logging, leak detection, allocation policy, signal handling, coverage, string/memory interceptors, coredump behavior, and reporting controls.

## Control Flow
Control flow is external to the file: includers define `COMMON_FLAG` and expand the table. Some defaults are compile-time expressions over platform macros, for example `detect_leaks`, `log_to_syslog`, `allocator_release_to_os_interval_ms`, `disable_coredump`, and `enable_symbolizer_markup`.

## Dependencies
The table expects `COMMON_FLAG` to be defined and uses types declared by `sanitizer_flags.h`, including `HandleSignalMode`, integer aliases, and platform macros from the sanitizer configuration.

## Integration Points
`CommonFlags` layout, `SetDefaults`, parser registration, and help text all come from this file. Many other runtime components read these flags, including report logging, symbolization, allocation, interceptors, signal handling, coverage, and leak checking.

## Risks
Because one table drives several generated uses, a bad type/default pair can break builds or misparse options globally. Defaults with platform conditionals require care when adding ports. Descriptions are user-facing help text and should stay synchronized with behavior.

## Test/Build Signals
Compilation with every supported sanitizer/platform combination validates types and defaults. Flag parser tests and help-output checks should catch registration omissions or mismatched descriptions.
