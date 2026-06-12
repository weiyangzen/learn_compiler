# Research: sources/linux/arch/sparc/include/asm/smp_64.h

## Purpose
SPARC64 SMP helpers for CPU masks, sibling maps, scheduler pokes, and call-function IPIs.

## Important APIs/Data Structures
- Key macros/constants: `raw_smp_processor_id`, `hard_smp_processor_id`, `smp_fill_in_sib_core_maps`, `smp_fetch_global_regs`, `smp_fetch_global_pmu`, `smp_init_cpu_poke`, `scheduler_poke`.
- Exported or inline entry points: `DECLARE_PER_CPU`, `smp_init_cpu_poke`, `scheduler_poke`, `arch_send_call_function_single_ipi`, `arch_send_call_function_ipi_mask`, `hard_smp_processor_id`, `smp_fill_in_sib_core_maps`, `cpu_play_dead`, and 11 more.
- Important data structures/types: `cpumask`, `seq_file`.

## Control Flow
Control flow is cross-CPU: boot code initializes per-CPU state, IPIs or mailbox messages fan out to target CPUs, and helper entry points expose scheduler pokes or call-function dispatch into the rest of the kernel. The header mostly defines the contracts and message constants that make that path stable.

## Dependencies
- Direct includes: `<linux/threads.h>`, `<asm/asi.h>`, `<asm/starfire.h>`, `<asm/spitfire.h>`, `<linux/cpumask.h>`, `<linux/cache.h>`, `<linux/bitops.h>`, `<linux/atomic.h>`, and 1 more.
- Several symbols are declarations only, so link-time satisfaction from other SPARC objects is required.

## Integration Points
It connects scheduler IPI paths, per-CPU topology maps, and platform interrupt routing on SPARC64 SMP systems.

## Risks
- Most symbols here are low-level ABI or MM contracts, so even small field or bit changes can silently break assembly code or generic helpers that assume exact layouts.
- The header is macro-heavy, which increases the chance of type surprises, double evaluation, or include-order coupling if callers are not disciplined.
- There is explicit 32-bit versus 64-bit split behavior here, so parity bugs across the two variants are a realistic maintenance risk.

## Test/Build Signals
This is a SPARC64 header with include guards and mostly compile-time surface area, so the first build signal is successful inclusion in the architecture objects that consume it. Per-CPU declarations mean SMP-enabled builds are the most meaningful configuration signal for this file.
