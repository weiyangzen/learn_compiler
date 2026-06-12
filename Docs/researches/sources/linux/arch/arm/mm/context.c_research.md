# Research: sources/linux/arch/arm/mm/context.c

## Purpose
- Implements ARM MMU context-ID and ASID lifecycle management, including rollover handling, reserved ASID tracking, optional ContextIDR PID updates, and TTBR0 safety during context switches.

## Important APIs/Data Structures
- Global ASID state: `asid_generation`, `asid_map`, per-CPU `active_asids`, per-CPU `reserved_asids`, and `tlb_flush_pending`.
- Core helpers `flush_context`, `check_update_reserved_asid`, `new_context`, and `check_and_switch_context` from the MMU context-switch path.
- Optional hooks `a15_erratum_get_cpumask` for `CONFIG_ARM_ERRATA_798181` and `contextidr_notifier`/`contextidr_notifier_init` for `CONFIG_PID_IN_CONTEXTIDR`.

## Control Flow
- On a context switch, `check_and_switch_context` compares the current mm context against the active ASID generation and either reuses or allocates a new ASID.
- When the ASID space rolls over, `flush_context` snapshots per-CPU active ASIDs into the reserved set, rebuilds the bitmap, marks all CPUs pending for TLB flush, and flushes the icache if the core has ASID-tagged VIVT I-cache.
- Non-LPAE builds can temporarily point TTBR0 at the reserved global swapper tables via `cpu_set_reserved_ttbr0` so speculative walks cannot touch partially updated user tables.
- If `CONFIG_PID_IN_CONTEXTIDR` is enabled, the thread notifier updates the ContextIDR PID bits on each thread switch while preserving the ASID bits.

## Dependencies
- Uses `asm/mmu_context.h`, `asm/proc-fns.h`, `asm/tlbflush.h`, and `asm/thread_notify.h` for MMU register operations and switch notifications.
- Relies on generic scheduler/MM structures such as `struct mm_struct`, `thread_info`, per-CPU state, cpumasks, and atomic64 operations.

## Integration Points
- Called from the ARM context-switch path that installs TTBRs and moves between address spaces.
- Interacts with global cache/TLB maintenance through `__flush_icache_all` and deferred per-CPU TLB flush bookkeeping.
- Feeds erratum code that needs to locate sibling CPUs sharing the same ASID.

## Risks
- Any missed reserved-ASID update or rollover bug can let a new task observe stale TLB or cache lines tagged with an old address-space identity.
- TTBR0 handling is especially sensitive on non-LPAE systems because speculative table walks during a switch can consume partially built user mappings.
- ContextIDR notifier mistakes affect debugging/tracing observability and can clobber the low ASID bits if masking is wrong.

## Test/Build Signals
- Build-time behavior varies with `CONFIG_ARM_LPAE`, `CONFIG_PID_IN_CONTEXTIDR`, `CONFIG_ARM_ERRATA_798181`, and `CONFIG_CPU_HAS_ASID` users upstream.
- Runtime signals include unexplained cross-process memory aliasing, stale translations after heavy process churn, or trace/debug tools seeing incorrect ContextIDR values.
