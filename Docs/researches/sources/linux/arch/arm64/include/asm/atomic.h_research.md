# Research: sources/linux/arch/arm64/include/asm/atomic.h

## Purpose
This header defines the arm64 architecture atomic API surface in terms of the underlying LSE-or-LL/SC implementation selector. It gives the generic kernel atomic layer inline entry points for 32-bit and 64-bit arithmetic and fetch operations.

## Important APIs/Data Structures
- Macro generators `ATOMIC_OP`, `ATOMIC_FETCH_OPS`, `ATOMIC64_OP`, and `ATOMIC64_FETCH_OPS` produce `arch_atomic_*` and `arch_atomic64_*` functions.
- The implementation hook is `__lse_ll_sc_body(...)`, which chooses between Large System Extensions instructions and LL/SC fallbacks.
- Also defines `arch_atomic_read`, `arch_atomic_set`, and `arch_atomic64_dec_if_positive`.
- The tail of the file maps many architecture-generic names to the generated inline functions.

## Control Flow
- Each generated function is a one-line wrapper around `__lse_ll_sc_body`, so runtime control flow lives in the selected backend rather than this header.
- The header's main job is to generate the full matrix of relaxed/acquire/release/full-barrier variants for add/sub/and/or/xor/andnot and return/fetch forms.

## Dependencies
- Includes `asm/barrier.h`, `asm/cmpxchg.h`, and `asm/lse.h`.
- Depends on `atomic_t` and `atomic64_t` layout from generic kernel types.

## Integration Points
- Forms the architecture contract consumed by the generic Linux atomic API.
- Delegates compare-and-exchange support to `cmpxchg` headers and execution strategy selection to `lse.h`.

## Risks
- Naming and macro expansion must stay exactly aligned with generic kernel expectations or the architecture atomic API becomes incomplete.
- Because this header hides the LSE versus LL/SC choice, performance or memory-order bugs in the lower layers affect every generated function.

## Test/Build Signals
- Build-time coverage is broad because atomics are used across the kernel.
- Runtime validation comes from generic kernel locking, refcounting, and atomic API tests rather than file-specific tests.
- The large alias block at the end also serves as a compile-time completeness check for expected symbol names.
