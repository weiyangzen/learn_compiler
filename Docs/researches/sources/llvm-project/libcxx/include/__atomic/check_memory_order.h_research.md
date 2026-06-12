# Research: sources/llvm-project/libcxx/include/__atomic/check_memory_order.h

## Purpose
Defines macros or attributes used to validate memory_order arguments for atomic load, store, wait, and compare-exchange operations.

## Important APIs/Data Structures
Provides `_LIBCPP_CHECK_STORE_MEMORY_ORDER`, `_LIBCPP_CHECK_LOAD_MEMORY_ORDER`, `_LIBCPP_CHECK_WAIT_MEMORY_ORDER`, and `_LIBCPP_CHECK_EXCHANGE_MEMORY_ORDER` style hooks used as function annotations or assertions depending on compiler support.

## Control Flow
Atomic member/free functions attach these checks to their declarations. When compiler diagnostics or hardening assertions are available, invalid memory order combinations are diagnosed; otherwise the macros degrade to no-ops while keeping signatures portable.

## Dependencies
Depends on libc++ config and memory order definitions/diagnostic attribute support.

## Integration Points
Included by `atomic.h` and `atomic_ref.h` to keep memory-order validation consistent across owning and non-owning atomic types.

## Risks
Overly strict checks can reject valid code, while weak checks can miss undefined or invalid order use. Compare-exchange success/failure pairing is especially subtle.

## Test/Build Signals
Compile-fail/pass tests for invalid store, load, wait, and compare-exchange orders are the key signals, along with builds on compilers without the diagnostic attributes.
