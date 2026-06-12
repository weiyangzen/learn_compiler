# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/tests/CMakeLists.txt

## Purpose
This CMake file defines how Scudo standalone unit tests are built across supported architectures and wrapper variants.

## Important APIs and Data Structures
It creates the `ScudoUnitTests` custom target, defines `SCUDO_UNITTEST_CFLAGS`, `SCUDO_UNITTEST_LINK_FLAGS`, `SCUDO_TEST_ARCH`, and test source lists. The `add_scudo_unittest` macro wraps `generate_compiler_rt_tests`, builds a static runtime library from `RTScudoStandalone` object files plus optional additional runtime objects, and registers architecture-specific test binaries.

## Control Flow
CMake first configures include paths and common flags, conditionally adds debug, Android TLS, GWP-ASan, thread-safety, libatomic, and libc-specific adjustments, then defines one main C++ Scudo unit test, one C wrapper test, and one C++ wrapper test. Each configured architecture gets a separate runtime archive and generated test target.

## Dependencies
The file depends on Compiler-RT CMake variables and helper macros such as `append_list_if` and `generate_compiler_rt_tests`. It links against gtest, sanitizer C++ test libraries, pthread, no-PIE flags, unwinder libraries, optional libatomic, and optional GWP-ASan runtime objects.

## Integration Points
All listed Scudo test sources, including allocator, atomic, bytemap, checksum, chunk, primary, quarantine, release, report, secondary, strings, stats, and wrappers, are integrated through this build definition. Header dependencies include `SCUDO_HEADERS` and `scudo_unit_test.h`.

## Risks
Platform conditionals alter source lists and flags, so missing variables or unsupported flags can break specific builds. The `-no-pie` and pthread assumptions are host/toolchain sensitive. Optional runtime object additions must match target names for each architecture.

## Test and Build Signals
Successful configuration should produce `ScudoUnitTest-<arch>-Test`, `ScudoCUnitTest-<arch>-Test`, and `ScudoCxxUnitTest-<arch>-Test` targets. Debug builds define `SCUDO_DEBUG` and hook test macros; compilers with thread-safety support build with `-Werror=thread-safety`.
