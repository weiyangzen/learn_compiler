# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_atomic.h

## Purpose

This header defines sanitizer-local atomic types and memory-order constants, then dispatches to compiler-specific implementations. It avoids depending on `<atomic>` while giving sanitizer runtimes a small consistent atomic API.

## Important APIs/Data Structures

`memory_order` mirrors compiler `__ATOMIC_*` values when available, otherwise uses sanitizer-defined bit values. Atomic wrapper structs include `atomic_uint8_t`, `atomic_uint16_t`, `atomic_sint32_t`, `atomic_uint32_t`, `atomic_uint64_t`, and `atomic_uintptr_t`, each exposing a `Type` alias and volatile storage named `val_dont_use`. `atomic_uint64_t` is explicitly 8-byte aligned. Convenience helpers `atomic_load_relaxed` and `atomic_store_relaxed` wrap the generic API.

## Control Flow

The preprocessor includes `sanitizer_atomic_clang.h` for Clang/GCC or `sanitizer_atomic_msvc.h` for MSVC, and rejects unsupported compilers. Runtime operations are supplied by those implementation headers.

## Dependencies

It includes `sanitizer_internal_defs.h` for integer types, alignment support, and compiler/platform macros. Implementation headers depend on builtin atomics or platform intrinsics.

## Integration Points

Sanitizer common code uses these atomics for verbosity, allocator stats, crash-state acquisition, mmap accounting, synchronization flags, and many tool runtimes that need low-level atomics without standard-library initialization.

## Risks

The wrapper storage is intentionally exposed only to implementation headers; direct access can break memory ordering. The fallback memory-order values must be compatible with MSVC implementation expectations. Alignment, especially for 64-bit atomics on 32-bit platforms, is a correctness concern.

## Test/Build Signals

Signals include compiler-rt builds with Clang/GCC and MSVC, atomic operation unit tests, sanitizer runtime stress tests under concurrency, and 32-bit builds checking 64-bit atomic alignment and linking requirements.
