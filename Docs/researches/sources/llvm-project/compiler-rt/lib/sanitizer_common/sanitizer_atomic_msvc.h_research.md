# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_atomic_msvc.h

## Purpose

This header implements the sanitizer atomic API for MSVC using compiler intrinsics and small inline assembly where necessary. It is selected by `sanitizer_atomic.h` for `_MSC_VER` builds.

## Important APIs/Data Structures

The file declares MSVC intrinsics for barriers, pause, exchange, exchange-add, and compare-exchange operations across 8-, 16-, 32-, 64-bit, and pointer widths. It implements `atomic_signal_fence`, `atomic_thread_fence`, `proc_yield`, generic `atomic_load`/`atomic_store`, overloaded `atomic_fetch_add`/`atomic_fetch_sub`, overloaded `atomic_exchange`, overloaded `atomic_compare_exchange_strong`, and templated `atomic_compare_exchange_weak`.

## Control Flow

Loads and stores use direct volatile access for relaxed order and compiler barriers around stronger orders; seq-cst stores add a hardware fence. Fetch-add/sub delegate to `_InterlockedExchangeAdd` or `_InterlockedExchangeAdd64` depending on pointer width. Exchange and compare-exchange operations call the appropriate intrinsic; 32-bit x86 has an inline-assembly fallback for 8-bit compare-exchange.

## Dependencies

The implementation depends on MSVC intrinsic support and atomic wrapper definitions from `sanitizer_atomic.h`. It relies on sanitizer checks and integer typedefs from the common headers.

## Integration Points

This is the Windows/MSVC backend for sanitizer common atomics, used by allocator accounting, reporting, hooks, crash state, and synchronization code compiled without the Clang/GCC atomic builtins.

## Risks

The file comments note that 64-bit load/store are not atomic on 32-bit builds. Several functions ignore the explicit memory-order parameter because MSVC intrinsics imply strong ordering. Inline assembly support is limited to applicable MSVC x86 modes and is not portable to x64.

## Test/Build Signals

Signals include MSVC compiler-rt builds, Windows sanitizer runtime tests, 32-bit and 64-bit atomic operation tests, and concurrency stress tests exercising pointer and 64-bit compare-exchange paths.
