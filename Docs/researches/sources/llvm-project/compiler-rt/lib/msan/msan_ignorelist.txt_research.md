# Research: sources/llvm-project/compiler-rt/lib/msan/msan_ignorelist.txt

## Purpose
Provides the default MemorySanitizer ignorelist resource for functions or sources that should not be instrumented.

## Important APIs/Data Structures
The active entry is `fun:__gxx_personality_*`, which disables instrumentation for C++ exception personality routines. The comments document example `fun:` and `src:` patterns.

## Control Flow
No executable control flow. The compiler consumes the ignorelist during instrumentation when passed through `-fsanitize-ignorelist`.

## Dependencies
Depends on compiler sanitizer ignorelist syntax. The MSan build installs this as a resource, and tests use the generated output path.

## Integration Points
`lib/msan/CMakeLists.txt` packages it as `msan_ignorelist`; `lib/msan/tests/CMakeLists.txt` passes it while building instrumented libc++ to avoid instrumenting `__gxx_personality_v0`.

## Risks
Overbroad patterns can hide real uninitialized-memory bugs. Missing the personality-function suppression can break exception handling or cause noisy false positives in instrumented C++ runtimes.

## Test/Build Signals
Build signal comes from resource installation. Runtime signal appears in MSan C++/libc++ tests involving exceptions and stack unwinding.
