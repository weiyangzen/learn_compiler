# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_atomic_msvc.h

## Purpose
Implements the sanitizer atomic API for MSVC using compiler intrinsics and Windows interlocked primitives.

## Important APIs/Data Structures
- Declares and marks MSVC intrinsics such as `_ReadWriteBarrier`, `_mm_mfence`, `_mm_pause`, `_InterlockedExchange*`, `_InterlockedExchangeAdd*`, and `_InterlockedCompareExchange*`.
- Fence helpers: `atomic_signal_fence`, `atomic_thread_fence`.
- `proc_yield(int cnt)`: repeated `_mm_pause`.
- Generic `atomic_load` and `atomic_store` templates for supported wrapper types.
- Specialized overloads for:
  `atomic_fetch_add` / `atomic_fetch_sub` on `atomic_uint32_t` and `atomic_uintptr_t`
  `atomic_exchange` on 8/16/32-bit atomics
  `atomic_compare_exchange_strong` on 8/16/32/64-bit and pointer-width atomics
- `atomic_compare_exchange_weak` aliases the strong version.

## Control Flow
Loads and stores use direct volatile access plus fences for non-relaxed orderings. Read-modify-write operations route to the corresponding interlocked intrinsic. On 32-bit non-Win64, `atomic_compare_exchange_strong` for 8-bit values falls back to inline x86 assembly because the intrinsic coverage differs. Sequentially consistent stores add an explicit thread fence after the volatile write.

## Dependencies
- Included only through `sanitizer_atomic.h`.
- Depends on MSVC intrinsic support and Windows pointer-size distinctions through `_WIN64`.
- Uses sanitizer `DCHECK` and integer typedefs.

## Integration Points
This backend underpins shared runtime state for Windows sanitizer builds. It is particularly relevant to allocator/accounting code that expects `atomic_uintptr_t` arithmetic and compare-exchange support.

## Risks
- The file explicitly notes that 64-bit load/store are not atomic on 32-bit builds; that is a real semantic gap compared with the Clang backend and can matter if wider atomics are used there.
- The mix of fences plus volatile access approximates the requested memory orders but is not as precise as builtin atomics.
- Specialized overload coverage is narrower than the templated Clang backend; adding new atomic wrapper types would require manual expansion here.

## Test/Build Signals
Key signals are successful MSVC builds on both 32-bit and 64-bit Windows, plus concurrency tests that cover fetch-add, compare-exchange, and crash-state acquisition. The 32-bit path deserves special attention because of the 8-bit inline assembly and non-atomic 64-bit comment.
