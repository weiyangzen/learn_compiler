# Research: sources/llvm-project/lld/test/CMakeLists.txt

## Purpose
Configures the LLD lit test suite, unit-test lit configuration, tool dependencies, and legacy test targets.

## Important APIs/Data Structures
Uses `llvm_canonicalize_cmake_booleans`, two `configure_lit_site_cfg` calls, `LLD_TEST_DEPS`, `add_lit_testsuite(check-lld ...)`, `add_custom_target(lld-test-depends ...)`, `add_lit_testsuites`, and legacy `lld-test` target wiring.

## Control Flow
CMake canonicalizes feature booleans, writes lit site configs, builds the dependency list depending on standalone mode and examples, registers `check-lld`, creates a dependency-only target, registers sub-suites, and aliases `lld-test` to `check-lld`.

## Dependencies
Depends on LLVM lit CMake helpers, LLD source/binary paths, LLVM tools used by tests, and optional example plugin `Bye`.

## Integration Points
Connects source tests under `lld/test` to build-tree generated configs and LLVM tool targets such as FileCheck, llvm-mc, yaml2obj, and llvm-readobj.

## Risks
Missing dependencies cause tests to fail at runtime despite a successful build. Standalone versus monorepo modes need different dependency assumptions.

## Test/Build Signals
The main signal is successful `ninja check-lld` or `ninja lld-test`; CMake configure output confirms generated lit site files.
