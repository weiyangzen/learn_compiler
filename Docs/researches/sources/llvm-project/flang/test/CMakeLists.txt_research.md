# Research: sources/llvm-project/flang/test/CMakeLists.txt

## Purpose
Configures the Flang lit regression, unit, and non-GTest test suites and collects tool/test dependencies for `check-flang`.

## Important APIs/Data Structures
Important CMake data includes `FLANG_TEST_DEPENDS`, `FLANG_TEST_PARAMS`, `FLANG_TOOLS_DIR`, generated lit site configs, `HAVE_LDBL_MANT_DIG_113`, and custom targets `flang-test-depends` and `check-flang`.

## Control Flow
The file configures lit site files, assembles required tools depending on standalone/in-tree builds and enabled examples/plugins/OpenMP, creates a dependency target, then registers lit test suites against either the binary or source tree.

## Dependencies
Depends on LLVM lit CMake helpers, Flang build variables, generated tools (`flang`, `fir-opt`, `tco`, `bbc`), LLVM testing tools such as `FileCheck`, and optional examples/OpenMP runtime artifacts.

## Integration Points
Integrated with the top-level LLVM/Flang build as the main regression entry point. Test files in this work item rely on substitutions and features configured here.

## Risks
Risks include missing dependencies causing lit failures in clean builds, standalone/in-tree path divergence, incorrect f128 feature detection, and target-triple environment misconfiguration.

## Test/Build Signals
Primary signal is `ninja check-flang` or equivalent successfully configuring and running. CMake configure errors and unresolved lit substitutions expose issues early.
