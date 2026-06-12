# Research: sources/llvm-project/clang-tools-extra/clangd/test/CMakeLists.txt

## Purpose

Configures clangd's lit-based integration test suite and test dependencies.

## Important APIs and Data Structures

`CLANGD_TEST_DEPS`, `configure_lit_site_cfg()`, and lit target setup are the important CMake constructs.

## Control Flow

CMake lists binaries and libraries required by tests, generates site configuration from templates, and registers test suites with LLVM's lit infrastructure.

## Dependencies

Depends on LLVM/Clang CMake test macros, clangd-built tools, and the test input tree.

## Integration Points

Integrates clangd tests into the broader LLVM check targets.

## Risks

Missing dependencies cause lit tests to fail at runtime even if compilation succeeds; path variables must match build-tree layout.

## Test and Build Signals

Signals are successful `check-clangd` or equivalent lit invocations and generated lit site configs.
