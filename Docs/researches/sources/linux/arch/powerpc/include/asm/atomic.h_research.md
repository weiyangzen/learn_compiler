# Research: sources/linux/arch/powerpc/include/asm/atomic.h

## Purpose
Implements PowerPC atomic integer and atomic64 primitives using load-reserve/store-conditional loops and architecture-specific barriers. It is the architecture backend for the generic atomic API.

## Important APIs/Data Structures
Key APIs are `arch_atomic_read/set`, the macro-generated `arch_atomic_add/sub/and/or/xor*` families, `arch_atomic_fetch_add_unless`, `arch_atomic_dec_if_positive`, and the parallel `arch_atomic64_*` family on PPC64. Important support macros are `__atomic_acquire_fence()`, `__atomic_release_fence()`, `PPC_ATOMIC_ENTRY_BARRIER`, and `PPC_ATOMIC_EXIT_BARRIER` coming from included barrier/compat headers.

## Control Flow
Most operations spin in `lwarx`/`stwcx.` or `ldarx`/`stdcx.` retry loops until the reservation succeeds. Read/set helpers special-case `CONFIG_PPC_KERNEL_PREFIXED` to avoid problematic compiler-generated prefixed offsets, and ordered variants layer acquire/release fences around the relaxed loops.

## Dependencies
Depends on `cmpxchg.h`, `barrier.h`, `asm-compat.h`, and compiler support for inline asm constraints. Correctness also depends on PowerPC reservation semantics and configuration differences between 32-bit, 64-bit, and prefixed-instruction kernels.

## Integration Points
This header underpins generic refcounts, locking, MM, and scheduler code across the architecture. Nearly every subsystem that uses `atomic_t` or `atomic64_t` eventually relies on these primitives.

## Risks
Ordering bugs or inline-asm constraint mistakes here would have system-wide consequences. The prefixed-instruction workaround and the split 32/64-bit implementations are maintenance hotspots because they depend on toolchain behavior as well as CPU semantics.

## Test/Build Signals
Build signals are broad: successful compilation of atomic users across PPC32/PPC64 and toolchains is a first check. Runtime confidence comes from lock/refcount stress, memory-order litmus behavior, and kernel selftests that exercise atomic semantics.
