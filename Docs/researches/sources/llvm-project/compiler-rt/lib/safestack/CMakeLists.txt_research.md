# Research: sources/llvm-project/compiler-rt/lib/safestack/CMakeLists.txt

## Purpose
Configures the compiler-rt SafeStack runtime library.

## Important APIs/Data Structures
Defines `SAFESTACK_SOURCES`, `SAFESTACK_CFLAGS`, and per-arch `add_compiler_rt_runtime(clang_rt.safestack ...)` invocations. Uses the `safestack` component and `RTInterception` object library.

## Control Flow
The file adds the SafeStack compiler-rt component, records `safestack.cpp` as the runtime source, includes parent directories, adopts sanitizer common CFLAGS, and builds a static runtime for each `SAFESTACK_SUPPORTED_ARCH` with interception objects but intentionally without sanitizer_common runtime dependency.

## Dependencies
Depends on compiler-rt CMake helpers, `SAFESTACK_SUPPORTED_ARCH`, `SANITIZER_COMMON_CFLAGS`, and the `RTInterception.<arch>` object library.

## Integration Points
Produces `clang_rt.safestack`, consumed by compiler driver support for SafeStack instrumentation.

## Risks
The comment notes the runtime intentionally avoids sanitizer_common for security-sensitive triviality; adding dependencies can violate that design. The comment has a typo in `deppend`, but behavior is unaffected.

## Test/Build Signals
Successful builds for every supported architecture are the primary signal. SafeStack runtime tests elsewhere should validate linking and thread unsafe-stack behavior.

