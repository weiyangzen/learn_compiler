# Research: sources/llvm-project/compiler-rt/test/fuzzer/CMakeLists.txt

## Purpose

`sources/llvm-project/compiler-rt/test/fuzzer/CMakeLists.txt` declares the libFuzzer lit test suites, per-architecture configurations, standard-library variants, and runtime dependencies used by compiler-rt's `check-fuzzer` targets.

## Important APIs/Data Structures

The important CMake variables and helpers are `LIBFUZZER_TEST_DEPS`, `FUZZER_TEST_ARCH`, `LIBFUZZER_TESTSUITES`, `test_fuzzer`, `configure_lit_site_cfg`, `get_test_cc_for_arch`, `darwin_filter_host_archs`, `list_intersect`, and `add_lit_testsuite`. The `test_fuzzer(stdlib)` macro is the central data structure-like unit: it derives a config suffix, compiler, target architecture, platform settings, and lit site config for each supported architecture and standard-library mode.

## Control Flow

CMake first builds the dependency list from sanitizer/runtime availability, adds unit-test dependencies, and configures the libFuzzer unit-test lit site. The `test_fuzzer` macro then expands each requested C++ standard-library mode across `FUZZER_TEST_ARCH`, computes target compiler flags, configures a per-architecture `lit.site.cfg.py`, and appends the resulting directory to `LIBFUZZER_TESTSUITES`. Linux additionally creates libc++ and static-libc++ variants when available, and Apple handling creates extra platform/architecture suites for non-host Apple targets.

## Dependencies

This file depends on compiler-rt and LLVM CMake variables such as `SANITIZER_COMMON_LIT_TEST_DEPS`, `COMPILER_RT_HAS_UBSAN`, `COMPILER_RT_HAS_ASAN`, `COMPILER_RT_HAS_MSAN`, `COMPILER_RT_HAS_DFSAN`, `COMPILER_RT_HAS_LLD`, `LLVM_ENABLE_PROJECTS`, `FUZZER_SUPPORTED_ARCH`, `COMPILER_RT_TEST_COMPILER`, libc++ availability flags, and Darwin platform metadata. It also depends on compiler-rt CMake helper macros for lit site configuration and target flag discovery.

## Integration Points

It integrates libFuzzer tests into the compiler-rt build by configuring `unit/lit.site.cfg.py` and per-target `lit.site.cfg.py` files, registering the aggregate `check-fuzzer` suite, and wiring runtime dependencies such as `fuzzer`, sanitizer runtimes, `FuzzerUnitTests`, `FuzzedDataProviderUnitTests`, optional `lld`, and optional libc++ build targets.

## Risks

Architecture or dependency filtering errors can silently skip supported test combinations, create lit configs with the wrong compiler flags, or run fuzzer tests before sanitizer runtimes and libc++ variants have been built. Apple and Linux branches are especially sensitive because they expand different platform and standard-library matrices.

## Test/Build Signals

There are no inline RUN lines because this is build configuration. The build signal is successful CMake configuration plus registered lit suites under `check-fuzzer` and, on Apple, platform-specific `check-fuzzer-<platform>-<arch>` targets. A healthy configuration produces lit site files for all intended architectures and standard-library variants and has complete dependencies for the selected sanitizer runtime set.
