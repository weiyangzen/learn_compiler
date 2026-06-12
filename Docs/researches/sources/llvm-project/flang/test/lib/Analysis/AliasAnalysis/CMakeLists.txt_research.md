# Research: sources/llvm-project/flang/test/lib/Analysis/AliasAnalysis/CMakeLists.txt

## Purpose
Builds the FIR alias-analysis test library used by `fir-opt` in test configurations.

## Important APIs/Data Structures
Defines `FIRTestAnalysis` from `TestAliasAnalysis.cpp` and links MLIR/FIR analysis dependencies.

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
