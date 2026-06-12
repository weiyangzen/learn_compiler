# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_atomic_clang.h

## Purpose

This header implements the sanitizer atomic API for Clang and GCC using `__atomic` builtins. It is not intended for direct inclusion; `sanitizer_atomic.h` selects it.

## Important APIs/Data Structures

It defines `atomic_signal_fence`, `atomic_thread_fence`, `proc_yield`, and templates for `atomic_load`, `atomic_store`, `atomic_fetch_add`, `atomic_fetch_sub`, `atomic_exchange`, `atomic_compare_exchange_strong`, and `atomic_compare_exchange_weak`. AIX-specific macros suppress Clang atomic-alignment warnings where 64-bit atomics may require libatomic.

## Control Flow

Each operation checks supported memory-order combinations and storage alignment, then delegates to the corresponding `__atomic_*` builtin. `proc_yield` emits a compiler memory barrier and, on x86, repeats the `pause` instruction. Compare-exchange uses strong seq-cst builtin semantics and the weak form delegates to the strong form.

## Dependencies

The file depends on definitions from `sanitizer_atomic.h`, including atomic wrapper types and `memory_order`. It relies on compiler support for `__atomic` builtins and inline assembly.

## Integration Points

This is the atomic backend for sanitizer runtimes built with Clang or GCC. It supports allocator stats, reporting synchronization, crash state, and tool-specific lock-free data structures.

## Risks

Some platforms may require linking libatomic for unsupported native widths. The compare-exchange implementation ignores the passed order and uses seq-cst to preserve prior behavior, which is conservative but may surprise callers expecting weaker ordering. Alignment checks are debug/runtime assumptions that must match wrapper layout.

## Test/Build Signals

Relevant signals are compiler-rt builds across Clang/GCC targets, AIX 32-bit builds for warning suppression and libatomic behavior, thread sanitizer stress tests, and unit tests for load/store/fetch/exchange/compare-exchange semantics.
