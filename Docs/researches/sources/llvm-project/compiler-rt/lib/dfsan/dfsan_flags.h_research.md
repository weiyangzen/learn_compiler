# Research: sources/llvm-project/compiler-rt/lib/dfsan/dfsan_flags.h

## Purpose
`dfsan_flags.h` defines the DFSan-specific runtime flag container and accessor. It is the typed in-memory representation of options parsed from `DFSAN_OPTIONS`.

## Important APIs/Data Structures
- `struct Flags` expands `dfsan_flags.inc` so every `DFSAN_FLAG` entry becomes a field.
- `Flags::SetDefaults()` is declared here and implemented in `dfsan.cpp`.
- `extern Flags flags_data` stores the global flag values.
- `flags()` returns a reference to `flags_data`.

## Control Flow
This header only declares structure and accessors. At runtime, `dfsan.cpp` calls `flags().SetDefaults()`, registers every flag from `dfsan_flags.inc` with a `FlagParser`, and parses `DFSAN_OPTIONS`.

## Dependencies
- Includes `dfsan_flags.inc` through the `DFSAN_FLAG` macro protocol.
- Implemented and populated by `dfsan.cpp`.
- Used by allocator, custom wrappers, origin handling, and runtime reporting code.

## Integration Points
- `flags().strict_data_dependencies` drives custom wrapper taint propagation decisions.
- `flags().zero_in_malloc` and `flags().zero_in_free` drive allocator shadow clearing.
- Origin flags control origin history length, per-stack limits, invariant checks, and stack trace depth.

## Risks
- Adding a flag requires updating `dfsan_flags.inc`; the macro expansion pattern means syntax errors affect every include site.
- Flag defaults affect runtime semantics globally and can change taint precision, memory cost, and diagnostics.
- `flags_data` must be initialized before code reads flags during runtime startup.

## Test/Build Signals
- `DFSAN_OPTIONS=help=1` should list every flag and description.
- Tests that change strict dependency, zeroing, or origin history options validate that the accessor is wired to parser state.
