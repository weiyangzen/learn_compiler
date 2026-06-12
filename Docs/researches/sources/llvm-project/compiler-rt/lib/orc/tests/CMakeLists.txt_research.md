# Research: sources/llvm-project/compiler-rt/lib/orc/tests/CMakeLists.txt

## Purpose

`tests/CMakeLists.txt` wires ORC runtime unit-test and tool targets into compiler-rt's test build. It creates runtime test libraries from ORC objects, configures per-architecture compile/link flags, and defines helper macros used by test and tool subdirectories.

## Important APIs and Data Structures

Important CMake constructs are custom targets `OrcRTUnitTests` and `OrcRTTools`, variables `ORC_UNITTEST_CFLAGS`, `ORC_TEST_ARCH`, `ORC_UNITTEST_LINK_FLAGS`, `ORC_DEPS`, functions/macros `add_orc_lib`, `get_orc_lib_for_arch`, `add_orc_unittest`, and `add_orc_tool`, plus subdirectory calls for `unit` and `tools`.

## Control Flow

Configuration sets include directories and flags, filters host architectures on Apple, builds static `RTOrc.test.*` libraries from runtime object targets, and defines macros that call `generate_compiler_rt_tests` for each supported architecture. Unit tests are added only when `COMPILER_RT_INCLUDE_TESTS` and `COMPILER_RT_CAN_EXECUTE_TESTS` permit them; tools are always entered through the tools subdirectory.

## Dependencies

The file depends on compiler-rt CMake helpers such as `CompilerRTCompile`, `generate_compiler_rt_tests`, `darwin_filter_host_archs`, ORC runtime object targets, gtest sources/flags, thread/unwinder/C++ link libraries, and platform feature variables.

## Integration Points

It is the root test-build bridge for this ORC runtime subtree. `tests/unit/CMakeLists.txt` uses `add_orc_unittest`, and `tests/tools/CMakeLists.txt` uses `add_orc_tool`.

## Risks

Architecture and OS filtering must match available runtime object targets. Missing libraries such as pthread, dl, rt, m, execinfo, or unwinder pieces can break non-Apple links. Unit tests are skipped when execution is disabled, so build-only configurations may miss runtime failures.

## Test and Build Signals

Build signals include `OrcRTUnitTests`, `OrcRTTools`, and `RTOrc.test.<arch>` targets appearing and linking. Test signals include generated per-architecture `OrcUnitTest-<arch>-Test` binaries when execution is enabled.
