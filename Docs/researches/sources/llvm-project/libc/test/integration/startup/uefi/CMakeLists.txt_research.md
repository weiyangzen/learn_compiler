# Research: sources/llvm-project/libc/test/integration/startup/uefi/CMakeLists.txt

## Purpose
Registers UEFI startup integration tests.

## Important APIs/data structures
Uses `add_custom_target`, `add_dependencies`, and `add_integration_test`.

## Control flow
Creates `libc-startup-tests`, attaches it to `libc-integration-tests`, and registers `startup_no_args_test` from `main_without_args.cpp`.

## Dependencies
Depends on the UEFI integration test environment and startup support.

## Integration points
Hooks UEFI startup coverage into the common libc integration test target.

## Risks
The suite is minimal, so it only catches basic entry failures.

## Test/build signals
Build configuration should create the `startup_no_args_test` integration target for UEFI.
