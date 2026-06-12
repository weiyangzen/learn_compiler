# Research: sources/icecream/services/job.h

## Purpose
`job.h` defines the in-memory model of a compilation request. It stores compiler identity, language, environment version, argument partitions, file paths, target platform, and a few feature toggles that matter for local versus remote compilation.

## Important APIs/Data Structures
- `Argument_Type` distinguishes `Arg_Local`, `Arg_Remote`, and `Arg_Rest`.
- `ArgumentsList` is a typed list of `(string, Argument_Type)` pairs with a convenience `append()` method.
- `CompileJob` owns language, compiler metadata, environment version, flags, input/output paths, working directory, target platform, and dwarf-fission/include-rewrite toggles.
- Helpers like `appendList()`, `operator<<` for `Language`, and `concat_args()` support logging and argument formatting.

## Control Flow
- The constructor initializes defaults and immediately derives the target platform.
- Mutators are mostly plain setters; runtime behavior comes from query methods implemented in `job.cpp`.

## Dependencies
- Standard C++ containers and stream types.
- `platform.cpp` indirectly through the constructor’s call to `setTargetPlatform()`.

## Integration Points
- `comm.h` and `comm.cpp` embed `CompileJob` in `CompileFileMsg`.
- Compiler wrapper code can classify arguments with the provided `Argument_Type` model and then serialize them for remote execution.

## Risks
- The class mixes transport-facing state with purely local fields such as compiler pathname and include-rewrite blocking.
- The `ArgumentsList` representation preserves order but not higher-level semantics, so callers must classify arguments correctly up front.
- `concat_args()` produces a debug-oriented string, not shell-safe quoting.

## Test/Build Signals
- Successful serialization in `comm.cpp` is the implicit build signal.
- No listed unit test targets `CompileJob` directly, so regressions would likely surface through broader compile-dispatch tests.
