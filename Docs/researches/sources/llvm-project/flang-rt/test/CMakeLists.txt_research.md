# Research: sources/llvm-project/flang-rt/test/CMakeLists.txt

## Purpose
Configures flang-rt lit-based regression and unit-test test suites. It generates site configuration files and creates the build targets needed to run runtime tests.

## Important APIs/data structures
Uses `llvm_canonicalize_cmake_booleans`, three `configure_lit_site_cfg` calls, `add_custom_target(flang-rt-test-depends)`, `add_dependencies`, `add_lit_testsuite`, and `add_lit_testsuites`. The key targets are `flang-rt-test-depends` and `check-flang-rt`.

## Control flow
CMake canonicalizes option booleans, configures the main, gtest, and non-gtest lit site configs, creates a dependency aggregation target, attaches runtime libraries and optional quadmath, then registers a `check-flang-rt` lit suite rooted at the binary test directory and a source-tree suite collection.

## Dependencies
Depends on LLVM CMake lit helpers, generated `lit.site.cfg.py.in` templates, runtime target `flang_rt.runtime`, and optionally `flang_rt.quadmath`.

## Integration points
This file connects the flang-rt build graph to LLVM's testing entry points. Unit-test CMake files add their test binaries to `flang-rt-test-depends`, so lit runs only after required binaries and libraries exist.

## Risks
Incorrect binary/source root configuration can make lit discover stale or missing tests. Optional quadmath and standalone-build booleans must stay consistent with the parent LLVM build.

## Test/build signals
Successful configuration should produce `check-flang-rt` and configured lit site files for main tests, GoogleTest unit tests, and old non-gtest unit tests.
