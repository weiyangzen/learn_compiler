# Research: sources/llvm-project/libcxx/test/libcxx/atomics/diagnose_invalid_memory_order.verify.cpp

## Purpose
Broadly verifies libc++ `diagnose_if` warnings for invalid memory-order arguments on `std::atomic<int>` member and free functions.

## Important APIs/Data Structures
Uses `std::atomic<int>`, volatile atomic references, load/store member APIs, free load/store APIs, and weak/strong compare-exchange member and free explicit APIs.

## Control Flow
Function `f` groups operations by kind: it annotates invalid orders with expected warnings and then calls valid orders to ensure they remain accepted. It also checks that single-order compare-exchange overloads do not warn.

## Dependencies
Includes `<atomic>` and requires `diagnose-if-support`.

## Integration Points
Provides the central compile-time diagnostic coverage for atomic memory-order preconditions outside the `atomic_ref`-specific tests.

## Risks
Only compile-time constant memory-order arguments can be diagnosed. The test is sensitive to diagnostic text and does not cover every atomic type.

## Test/Build Signals
Clang verify must see expected warnings for invalid orders and no unexpected warnings on valid or intentionally undiagnosed calls.
