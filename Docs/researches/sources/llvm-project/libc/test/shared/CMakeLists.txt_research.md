# Research: sources/llvm-project/libc/test/shared/CMakeLists.txt

## Purpose
Builds shared libc tests for shared math, shared string-to-number conversion, and shared RPC helpers.

## Important APIs/data structures
Uses `add_custom_target(libc-shared-tests)`, `add_fp_unittest`, and `add_libc_test`. It contains extensive dependency lists for shared math entry points and conditional full-build handling.

## Control flow
The file registers large floating-point shared math tests, registers `shared_str_to_num_test`, then conditionally registers `shared_rpc_test` only when not doing `LLVM_LIBC_FULL_BUILD`.

## Dependencies
Depends on shared math headers/functions, FP test helpers, str-to-float/integer support, and printf/RPC support for the RPC test.

## Integration points
Connects shared-library-facing code paths to the unit-test build graph.

## Risks
Large dependency lists are easy to desynchronize from shared math APIs; full-build gating can hide RPC coverage in some configurations.

## Test/build signals
Configured targets under `libc-shared-tests` and proper dependency resolution are the main build signals.
