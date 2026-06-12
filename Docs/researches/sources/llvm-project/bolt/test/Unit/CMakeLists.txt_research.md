# Research: sources/llvm-project/bolt/test/Unit/CMakeLists.txt

## Purpose
- Pre-aggregated profile or helper script fixture consumed by BOLT lit tests to drive deterministic profile-dependent behavior.
- In this subset it represents `BOLT unit-test configuration` and should be read as a focused test/fixture rather than production BOLT implementation code.

## Important APIs/Data Structures
- CMake commands: add_custom_target, add_dependencies, add_lit_testsuites, configure_lit_site_cfg, add_lit_testsuite.

## Control Flow
- CMake evaluates the commands in order to configure lit site files, add test dependencies, and create BOLT test targets: add_custom_target, add_dependencies, add_lit_testsuites, configure_lit_site_cfg, add_lit_testsuite.

## Dependencies
- No direct external dependency is declared in this file; consumers inherit the BOLT lit environment.

## Integration Points
- Belongs to BOLT unit-test configuration.
- Connects the directory to LLVM CMake targets and lit suite registration.

## Risks
- Configuration changes can silently skip or over-enable broad groups of tests.

## Test/Build Signals
- Source size: 17 lines, 514 bytes.
- No local CHECK directives were found.
