# Research: sources/linux/arch/powerpc/include/asm/local.h

## Purpose
Defines the PowerPC64 implementation of `local_t`, using interrupt-masked plain arithmetic rather than atomic instructions. On non-PPC64 builds it falls back to the generic implementation.

## Important APIs/Data Structures
Important APIs are `local_read`, `local_set`, `local_add/sub`, `local_add/sub_return`, `local_inc/dec`, `local_cmpxchg`, `local_try_cmpxchg`, `local_xchg`, `local_add_unless`, and the per-CPU convenience macros `__local_inc`, `__local_dec`, `__local_add`, `__local_sub`.

## Control Flow
Runtime control flow on PPC64 wraps each mutable operation with `powerpc_local_irq_pmu_save(flags)` and `powerpc_local_irq_pmu_restore(flags)`, then performs the arithmetic directly on `l->v`. Non-PPC64 uses generic local counter logic instead.

## Dependencies
Dependencies include per-CPU support, atomic and irqflags headers, and hardware IRQ helpers. The implementation assumes interrupt masking is the correct local-CPU serialization primitive for this architecture-specific flavor of `local_t`.

## Integration Points
This header integrates with generic kernel code that uses local counters for per-CPU bookkeeping while depending on efficient non-global synchronization semantics.

## Risks
The main risks are semantic drift and one obvious maintenance hazard: the `__local_dec(l)` macro currently increments instead of decrementing, which means any user of the raw macro would observe incorrect behavior. More broadly, the interrupt-masking strategy must stay consistent with PMU and local-CPU usage assumptions.

## Test/Build Signals
Build signals should include PPC64 and non-PPC64 compilation. Runtime coverage should exercise local counter arithmetic and compare/exchange paths, with special attention to any callers that rely on the raw `__local_*` macros.
