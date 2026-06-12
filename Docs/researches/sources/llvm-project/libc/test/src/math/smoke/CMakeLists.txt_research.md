# Research: sources/llvm-project/libc/test/src/math/smoke/CMakeLists.txt

## Purpose
This CMake file registers the LLVM libc math smoke-test suite and its individual floating-point unit-test targets. It maps many concrete `*_test.cpp` files to the shared `libc-math-smoke-tests` suite and declares their headers and dependencies.

## Important APIs/Data Structures
- `add_custom_target(libc-math-smoke-tests)` creates the aggregate smoke target.
- `add_dependencies(libc-math-unittests libc-math-smoke-tests)` folds smoke tests into the broader math unit-test target.
- `add_fp_unittest(...)` declares each test binary, its suite, sources, optional helper headers, and dependency targets.
- `HDRS` entries connect generated tests to helper headers such as `FAbsTest.h`, `AddTest.h`, `CanonicalizeTest.h`, `FmaTest.h`, `FModTest.h`, and the min/max families.

## Control Flow
The file is declarative. CMake processes each `add_fp_unittest` block to create a build target, attach it to `libc-math-smoke-tests`, compile the listed source file, and link the named libc implementation and support dependencies.

## Dependencies
Targets depend on libc math implementations (`libc.src.math.*`), headers such as errno/fenv/math macros, FP utilities (`fp_bits`, `cast`, generic arithmetic helpers), and shared test headers. The file itself depends on the LLVM libc CMake function `add_fp_unittest` being available.

## Integration Points
This is the build-system bridge between smoke-test source files and runnable test binaries. It ensures helper headers are tracked and implementation targets are built before the tests that exercise them.

## Risks
Dependency omissions can produce compile failures or stale rebuild behavior. Copy/paste target blocks can accidentally reference the wrong source or implementation target; one visible example is a `fminimum_numbf16_test` block referencing `fminimum_numf16_test.cpp` and `libc.src.math.fminimum_numf16`. Because the file is large and repetitive, local edits can affect many targets.

## Test/Build Signals
Successful CMake generation and build of `libc-math-smoke-tests` indicates all declared smoke tests have valid sources, headers, and target dependencies. Individual test failures then reflect behavior of the math implementations rather than registration itself.
