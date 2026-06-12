# Research: sources/llvm-project/flang/unittests/Common/CMakeLists.txt

## Purpose
Builds the common-support GoogleTest binary for Flang.

## Important APIs/Data Structures
Defines `FlangCommonTests` with enum, fast-int-set, and Fortran feature tests, linking `FortranSupport`.

## Control Flow
CMake evaluates configuration variables, adds subdirectories or targets, wires generated dependencies, and links the libraries needed by the associated tools or tests.

## Dependencies
Depends on LLVM/Flang CMake helper macros such as `add_flang_tool`, `add_flang_library`, `add_flang_unittest`, MLIR target-link helpers, and build options like `FLANG_INCLUDE_TESTS` or runtime feature flags.

## Integration Points
Integrated into the Flang build graph; downstream lit tests and tool invocations rely on the targets and substitutions produced here.

## Risks
Risks include missing link libraries, stale source membership, conditional test libraries not matching lit expectations, and standalone/in-tree build differences.

## Test/Build Signals
Build signals are successful CMake generation and target linking. Test signals come from `check-flang` and unit-test targets that depend on these configured artifacts.
