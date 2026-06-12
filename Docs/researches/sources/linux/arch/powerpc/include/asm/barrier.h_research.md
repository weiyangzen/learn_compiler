# Research: sources/linux/arch/powerpc/include/asm/barrier.h

## Purpose
Defines PowerPC memory-ordering primitives, speculative-execution barriers, and persistent-memory write barriers. It maps generic barrier semantics onto `sync`, `lwsync`, `eieio`, `mbar`, and patched no-spec sequences.

## Important APIs/Data Structures
Important macros include `__mb/__rmb/__wmb`, `__smp_mb/__smp_rmb/__smp_wmb`, `__smp_store_release`, `__smp_load_acquire`, `data_barrier(x)`, `barrier_nospec()`, and `pmem_wmb()`. `SMPWMB` and `NOSPEC_BARRIER_SLOT` are config-dependent internal selectors.

## Control Flow
Compile-time config selects the lighter-weight store barrier instruction and whether a no-spec patch site is emitted. Runtime use is direct macro expansion into inline asm; acquire/release helpers combine atomic type checks with the correct barrier sequence before or after loads/stores.

## Dependencies
Depends on `asm-const.h`, `ppc-opcode.h`, generic barrier fallbacks, and configuration such as `CONFIG_PPC64`, `CONFIG_BOOKE`, and `CONFIG_PPC_BARRIER_NOSPEC`.

## Integration Points
This is central infrastructure for atomics, locking, MM, RCU-style ordering, and mitigations. Many PowerPC low-level headers include it directly or indirectly.

## Risks
Barrier semantics are architecture-critical: a wrong choice between `sync`, `lwsync`, `eieio`, or patched no-spec sequences can create race or speculation bugs that are extremely hard to reproduce. Toolchain interaction also matters because some macros expand into patchable opcode names.

## Test/Build Signals
Build signal is wide compiler acceptance of inline asm expansions. Runtime confidence comes from concurrency stress, LKMM-style expectations, and mitigation validation on CPUs/configs that enable nospec patching.
