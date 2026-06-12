# Research: sources/llvm-project/compiler-rt/lib/asan/tests/asan_internal_interface_test.cpp

## Purpose
This file tests a narrow internal ASan interface for setting shadow memory bytes directly. It validates that shadow setters poison and unpoison application memory as expected.

## Important APIs/Data Structures
The test includes `asan_interface_internal.h` and calls internal shadow-setting APIs, particularly the `__asan_set_shadow_*` family exposed to instrumented code. It uses a `std::vector` allocation as the target region.

## Control Flow
The `SetShadow` test allocates memory, changes its shadow state through internal helpers, and checks access validity/poisoning through ASan test assertions.

## Dependencies
It depends on ASan internal headers, GTest utilities from `asan_test_utils.h`, and the runtime's shadow mapping behavior.

## Integration Points
It is in `ASAN_INST_TEST_SOURCES`, complementing public interface tests by verifying compiler/runtime internal ABI hooks.

## Risks
Internal APIs are not stable for external users. Shadow byte semantics and granularity are implementation details, so runtime layout changes can require test changes.

## Test/Build Signals
The `AddressSanitizerInternalInterface.SetShadow` GTest case passing under ASan instrumentation is the useful signal.
