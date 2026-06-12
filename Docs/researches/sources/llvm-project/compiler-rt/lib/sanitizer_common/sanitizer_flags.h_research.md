# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_flags.h

## Purpose
`sanitizer_flags.h` declares the common flag model shared across sanitizer runtimes. It provides the typed storage structure, global accessor, override helpers, and registration/finalization entry points.

## Important APIs/Data Structures
`HandleSignalMode` encodes signal handler policy as `kHandleSignalNo`, `kHandleSignalYes`, and `kHandleSignalExclusive`. `CommonFlags` is macro-expanded from `sanitizer_flags.inc`. Public helpers include `common_flags()`, `SetCommonFlagsDefaults`, `OverrideCommonFlags`, `SubstituteForFlagValue`, `RegisterCommonFlags`, `RegisterIncludeFlags`, and `InitializeCommonFlags`.

## Control Flow
The header provides inline access and mutation wrappers. The intended sequence is: set defaults, optionally override defaults for a tool, parse flags through a `FlagParser`, then call `InitializeCommonFlags`.

## Dependencies
It includes `sanitizer_internal_defs.h` and pulls in `sanitizer_flags.inc` under a `COMMON_FLAG` macro. Implementation depends on `sanitizer_flags.cpp` and parser types declared elsewhere.

## Integration Points
Sanitizer runtimes use the global common flag state to configure symbolization, logging, unwinding, interceptors, leak detection, coverage, and signal behavior. Tool-specific initialization can override `CommonFlags` before parsing user options.

## Risks
The header exposes a mutable global through helper functions, so initialization order matters. `OverrideCommonFlags` is only safe during startup before flags are used. Adding fields in the `.inc` file changes `CommonFlags` layout and parser registration.

## Test/Build Signals
Builds validate macro expansion for all flag types. Startup tests should assert the default/override/parse/finalize order and verify that consumers see the global `common_flags_dont_use` state.
