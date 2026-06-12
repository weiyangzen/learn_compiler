# Research: sources/llvm-project/compiler-rt/test/CMakeLists.txt

## Purpose
Configures compiler-rt test subdirectories and top-level lit integration.

## Important APIs/Data Structures
- CMake variables, add_lit_testsuite/add_lit_target, configure_lit_site_cfg, and compiler-rt test dependency lists define the build-facing API.

## Control Flow
- Control flow is defined by declarations and helper routines in this file and by callers elsewhere in compiler-rt.

## Dependencies
- Depends on surrounding compiler-rt CMake modules, sanitizer supported-architecture variables, and LLVM lit infrastructure.

## Integration Points
- Integrated by the parent compiler-rt build to enumerate lit suites and expose check targets.
- Downstream test directories inherit substitutions and dependencies configured here.

## Risks
- CMake changes can silently change which lit suites are configured for a platform or architecture.
- Incorrect dependencies or substitutions can produce tests that configure but fail at runtime.

## Test/Build Signals
- CMake configure should create the intended lit test suites and check targets without missing dependencies.
