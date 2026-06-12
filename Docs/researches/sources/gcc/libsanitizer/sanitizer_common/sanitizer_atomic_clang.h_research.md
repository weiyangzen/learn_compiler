# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_atomic_clang.h

## Purpose
Implements the sanitizer atomic API for Clang/GCC-family compilers using `__atomic_*` builtins. It is the primary backend for most non-MSVC sanitizer builds.

## Important APIs/Data Structures
- Fence helpers: `atomic_signal_fence`, `atomic_thread_fence`.
- `proc_yield(int cnt)`: emits a compiler barrier and x86 `pause` instructions for spin-wait backoff.
- Templated atomic operations:
  `atomic_load`
  `atomic_store`
  `atomic_fetch_add`
  `atomic_fetch_sub`
  `atomic_exchange`
  `atomic_compare_exchange_strong`
  `atomic_compare_exchange_weak`
- `_AIX`/32-bit Clang warning suppression macros around alignment-sensitive atomics.

## Control Flow
Each operation asserts allowed memory orders and alignment, then forwards directly to the corresponding compiler builtin. Compare-exchange intentionally ignores the caller-supplied order and uses sequential consistency for both success and failure paths to preserve behavior from the earlier `__sync` implementation on targets that may lower operations through `libatomic`.

## Dependencies
- Included only through `sanitizer_atomic.h`.
- Uses compiler-provided `__atomic_*` builtins and sanitizer `DCHECK`/type aliases.
- May rely on `libatomic` on targets without native support for some widths, especially 64-bit atomics on weaker platforms.

## Integration Points
Backs nearly all sanitizer synchronization on Clang/GCC targets, including allocator counters, singleton initialization, and crash-state gates. `proc_yield` is suited for spin loops in sanitizer mutex and wait logic.

## Risks
- Memory-order handling is asymmetric: compare-exchange always uses seq-cst regardless of the caller argument, which is conservative but can surprise maintainers expecting exact propagation.
- Alignment assumptions are enforced with debug checks; violating them in release builds could still produce undefined target-specific behavior.
- The AIX warning-suppression path exists because some 64-bit atomics lower to `libatomic`; changes here can impact build cleanliness on a niche target.

## Test/Build Signals
Signals include successful compilation on GCC/Clang targets, especially 32-bit and non-x86 builds where `libatomic` fallback may matter, plus runtime stress tests that exercise compare-exchange and spin-wait behavior.
