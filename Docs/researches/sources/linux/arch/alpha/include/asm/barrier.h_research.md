# Research: sources/linux/arch/alpha/include/asm/barrier.h

## Purpose
This header defines Alpha memory-barrier primitives and connects Alpha’s weakly ordered memory model to the kernel’s generic barrier framework.

## Important APIs/data structures
- `mb()`, `rmb()`, `wmb()`: map to Alpha `mb`/`wmb` instructions.
- `__smp_load_acquire(p)`: Alpha-specific acquire-load implementation using `READ_ONCE` plus compile-time atomic-type checking.
- `__ASM_SMP_MB`: expands to an inline `mb` instruction only on SMP builds.
- Includes `asm-generic/barrier.h` for the remainder of the barrier API.

## Control flow
There is no runtime branching beyond the `CONFIG_SMP` conditional definition of `__ASM_SMP_MB`. At compile time, generic barrier macros pick up these architecture hooks to form acquire/release/full barriers.

## Dependencies
- Generic barrier infrastructure in `asm-generic/barrier.h`.
- Kernel helpers like `compiletime_assert_atomic_type` and `__READ_ONCE`.

## Integration points
- Consumed by atomic operations, futexes, bitops, and general Alpha concurrency code.
- Supplies the `__ASM_SMP_MB` fragment embedded directly inside inline assembly retry loops in other headers.

## Risks
- Alpha’s memory model is notoriously weak; any under-specification here would create broad system-wide ordering bugs.
- `rmb()` maps to full `mb()`, favoring correctness over minimality, which may cost performance.

## Test/build signals
- Build validation is straightforward; runtime validation comes from concurrency correctness in SMP workloads, especially atomic/futex/bitops users.
