# Research: sources/linux/arch/sparc/include/asm/smp_32.h

## Purpose
SPARC32 SMP bring-up, mailbox, and cross-call interface declarations.

## Important APIs/Data Structures
- Key macros/constants: `raw_smp_processor_id`, `MSG_CROSS_CALL`, `MBOX_STOPCPU`, `MBOX_IDLECPU`, `MBOX_IDLECPU2`, `MBOX_STOPCPU2`, `hard_smp_processor_id`, `smp_setup_cpu_possible_map`.
- Exported or inline entry points: `cpu_panic`, `sun4m_init_smp`, `sun4d_init_smp`, `smp_callin`, `smp_store_cpu_info`, `smp_resched_interrupt`, `smp_call_function_single_interrupt`, `smp_call_function_interrupt`, and 8 more.
- Important data structures/types: `linux_prom_registers`, `seq_file`, `sparc32_ipi_ops`, `cpumask`.

## Control Flow
Control flow is cross-CPU: boot code initializes per-CPU state, IPIs or mailbox messages fan out to target CPUs, and helper entry points expose scheduler pokes or call-function dispatch into the rest of the kernel. The header mostly defines the contracts and message constants that make that path stable.

## Dependencies
- Direct includes: `<linux/threads.h>`, `<asm/head.h>`, `<linux/cpumask.h>`, `<asm/ptrace.h>`, `<asm/asi.h>`, `<linux/atomic.h>`.
- Several symbols are declarations only, so link-time satisfaction from other SPARC objects is required.

## Integration Points
This header integrates boot CPU bring-up, cross-call/IPI machinery, and CPU-state publication for classic SPARC32 SMP platforms.

## Risks
- Most symbols here are low-level ABI or MM contracts, so even small field or bit changes can silently break assembly code or generic helpers that assume exact layouts.
- The header is macro-heavy, which increases the chance of type surprises, double evaluation, or include-order coupling if callers are not disciplined.
- There is explicit 32-bit versus 64-bit split behavior here, so parity bugs across the two variants are a realistic maintenance risk.

## Test/Build Signals
This is a SPARC32 header with include guards and mostly compile-time surface area, so the first build signal is successful inclusion in the architecture objects that consume it.
