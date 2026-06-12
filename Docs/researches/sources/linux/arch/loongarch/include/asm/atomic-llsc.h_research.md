# Research: sources/linux/arch/loongarch/include/asm/atomic-llsc.h

## Purpose
This header implements LoongArch atomic operations using LL/SC retry loops for CPUs without AMO support. It is the software-loop backend selected when hardware atomics are unavailable.

## Important APIs/Data Structures
Like the AMO backend, it uses macro generators such as `ATOMIC_OP`, `ATOMIC_OP_RETURN`, `ATOMIC_FETCH_OP`, and `ATOMIC_OPS` to emit `arch_atomic_*` inline functions. The generated implementations explicitly use `ll.w`/`sc.w` sequences and branches back to retry labels when the store-conditional fails.

## Control Flow
Unlike the AMO version, these functions have visible control flow: load-linked, compute the new value, attempt store-conditional, and branch back on failure until the update succeeds. Separate macro instantiations handle arithmetic and bitwise operations, with relaxed variants emphasized in the alias definitions.

## Dependencies
It depends on `<linux/types.h>`, `<asm/barrier.h>`, and `<asm/cmpxchg.h>`, plus CPU support for the `ll.w` and `sc.w` instructions. Correct semantics also rely on the memory barrier model around LL/SC sequences.

## Integration Points
`atomic.h` includes this backend when `CONFIG_CPU_HAS_AMO` is not set. Generic atomic users never see the distinction directly, but architecture behavior depends on the selected backend matching the hardware capability.

## Risks
LL/SC loops are more fragile than AMO instructions because failure, livelock, and barrier behavior all matter. A small mistake in the retry path or result computation can create atomicity or forward-progress bugs under contention.

## Test/Build Signals
The build signal is successful compilation in non-AMO configurations. Runtime validation should focus on contention-heavy atomic updates and compare semantics with the AMO backend to ensure API equivalence.
