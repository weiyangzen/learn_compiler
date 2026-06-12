# Research: sources/linux/arch/x86/include/asm/vdso/processor.h

## Purpose
This header exposes a minimal processor utility layer for x86 vDSO code: a `pause`-based relaxation primitive and the vDSO `getcpu` entry point declaration.

## Important APIs/data structures
- `native_pause()` emits the `pause` instruction with a memory clobber.
- `cpu_relax()` is a thin wrapper around `native_pause()`.
- `__vdso_getcpu(unsigned *cpu, unsigned *node, void *unused)` is declared as a notrace vDSO entry point.

## Control flow
`cpu_relax()` and `native_pause()` are single-instruction helpers intended for busy-wait loops. `__vdso_getcpu()` is declared here but implemented elsewhere; its presence indicates user-space can query current CPU and NUMA node through the vDSO without a full syscall.

## Dependencies
- No direct includes beyond the include guard context; it relies on surrounding compilation units to provide `__always_inline` and `notrace`.
- Assembly use is suppressed when `__ASSEMBLER__` is defined.

## Integration points
- vDSO spin or retry loops can use `cpu_relax()` to reduce contention penalties.
- The vDSO symbol table exposes `__vdso_getcpu()` to user space, and kernel vDSO image construction must include the implementation matching this prototype.

## Risks
- The `pause` instruction is correct for x86 busy-wait loops, but its utility depends on callers using it only in polling paths.
- Prototype drift for `__vdso_getcpu()` would break symbol consumers or vDSO linkage.

## Test/build signals
- Build signal: consumers should compile with `cpu_relax()` inlined and the `__vdso_getcpu` prototype visible.
- Runtime signal: polling loops should not trap, and `getcpu` queries through the vDSO should match kernel expectations for CPU and NUMA node reporting.
