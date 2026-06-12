# Research: sources/llvm-project/compiler-rt/test/tsan/lit.cfg.py

## Purpose
Defines the lit test-suite configuration for the ThreadSanitizer test directory, including substitutions, features, compiler flags, and environment shaping used by the listed tests.

## Important APIs/Data Structures
- Declared/defined symbols: `get_required_attr`, `build_invocation`, `attr_value`, `default_tsan_opts`, `extra_cflags`, `tsan_incdir`, `clang_tsan_cflags`, `clang_tsan_cxxflags`, `libcxx_path`, `libcxx_incdir`, `libcxx_libdir`, `libcxx_a`.
- Important runtime APIs exercised: `atexit`, `read`.

## Control Flow
The file executes at lit configuration load time and may mark the directory unsupported based on feature predicates. It mutates lit substitutions so later RUN lines expand to the intended compiler, runtime, and helper commands.

## Dependencies
- No nontrivial dependency is declared beyond the compiler/runtime context supplied by the parent TSan lit configuration.

## Integration Points
- Passes sanitizer options through the lit environment to select diagnostic behavior.

## Risks
- The main risk is semantic drift in TSan interceptors or report text causing FileCheck expectations to become stale.

## Test/Build Signals
- Builds through the TSan lit compiler substitution, so compile and link failures are part of the signal.
- Runtime behavior is checked by executing the compiled binary under lit `%run`.
