# Research: sources/llvm-project/compiler-rt/lib/dfsan/dfsan_flags.inc

## Purpose
`dfsan_flags.inc` is the macro include file defining DFSan runtime options. It is included by `dfsan_flags.h` to create fields and by `dfsan.cpp` to set defaults and register command-line/environment parsing metadata.

## Important APIs/Data Structures
- Requires callers to define `DFSAN_FLAG(Type, Name, DefaultValue, Description)` before inclusion.
- Defines warnings for unimplemented functions and nonzero labels.
- Defines `strict_data_dependencies`, which controls whether custom wrappers propagate only obvious data dependencies.
- Defines origin controls: `origin_history_size`, `origin_history_per_stack_limit`, `store_context_size`, and `check_origin_invariant`.
- Defines allocator taint-clearing controls: `zero_in_malloc` and `zero_in_free`.

## Control Flow
The file contributes no standalone control flow. Its entries are expanded three ways: into `Flags` fields, into default assignments in `Flags::SetDefaults()`, and into parser registrations in `RegisterDfsanFlags()`.

## Dependencies
- The `origin_history_size` default references `Origin::kMaxDepth`, so include context must make `Origin` visible when defaults are compiled.
- Descriptions are consumed by sanitizer_common flag parser help output.

## Integration Points
- `dfsan.cpp` parses these flags from `DFSAN_OPTIONS`.
- `dfsan_custom.cpp` reads `strict_data_dependencies`.
- `dfsan_origin.h` reads origin history limits.
- `dfsan_allocator.cpp` reads allocation/free zeroing flags.

## Risks
- The `warn_nonzero_labels` description currently repeats the unimplemented-function wording, which can confuse help output.
- Defaults are ABI-observable runtime behavior; changing them can alter tests that assume strict dependency mode or heap shadow clearing.
- Because this is a macro include, missing line continuations or commas surface as compile errors in multiple translation units.

## Test/Build Signals
- Flag parser help output validates descriptions and defaults.
- Runtime tests can set `DFSAN_OPTIONS=strict_data_dependencies=0`, origin history limits, or zeroing flags to verify behavior changes.
