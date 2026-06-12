# Research: sources/linux/arch/x86/include/asm/hardirq.h

## Purpose
Defines x86 hardirq statistics layout and helper accessors for per-CPU IRQ accounting, including softirq-pending access and selected KVM/L1TF counters.

## Important APIs/Data Structures
- Exported or inline routines: `ack_bad_irq`, `arch_irq_stat_cpu`, `arch_irq_stat`, `__this_cpu_read`, `kvm_set_cpu_l1tf_flush_l1d`
- Key data structures: structs `<anonymous>`.
- Important macros/constants: `_ASM_X86_HARDIRQ_H`, `__ARCH_IRQ_STAT`, `inc_irq_stat`, `arch_irq_stat_cpu`, `arch_irq_stat`, `local_softirq_pending_ref`

## Control Flow
Interrupt paths increment per-CPU counters through macros like `inc_irq_stat()`, and reporting code reads totals via `arch_irq_stat_cpu()` and `arch_irq_stat()`.

## Dependencies
- Direct includes: `<linux/threads.h>`.
- Build signal from the file itself: approximately 97 lines of declarations/macros, which indicates this header is a non-trivial architecture contract.

## Integration Points
Feeds generic interrupt accounting and architecture-specific `/proc` or stats paths that read per-CPU IRQ metrics.

## Risks
Statistics code is less functionally critical than entry logic, but per-CPU layout mismatches can corrupt unrelated data or misreport interrupt behavior.

## Test/Build Signals
- Compile-time signal: this header must type-check against its direct includes and any configuration-guarded stubs or declarations it exposes.
- Runtime signal: correctness is inferred from the subsystems that include it, because the header itself mostly defines interfaces, constants, inline helpers, or data layout rather than standalone execution.
