# Research: sources/linux/arch/sparc/kernel/leon_smp.c

## Purpose
This file provides LEON SMP bring-up and inter-processor interrupt support. It handles secondary CPU startup, cache snooping configuration, broadcast timer setup, cross-call delivery, and the LEON-specific `sparc32_ipi_ops` implementation.

## Important APIs and Data Structures
- CPU bring-up hooks: `leon_cpu_pre_starting()`, `leon_cpu_pre_online()`, `leon_boot_cpus()`, `leon_boot_one_cpu()`, `leon_smp_done()`.
- Cache/IPI helpers: `leon_configure_cache_smp()`, `leon_ipi_init()`, `leon_send_ipi()`, `leon_ipi_single()`, `leon_ipi_mask_one()`, `leon_ipi_resched()`.
- Interrupt entry points: `leonsmp_ipi_interrupt()` and `leon_cross_call_irq()`.
- Per-CPU work state: `struct leon_ipi_work`.
- Serialized cross-call state: `ccall_info` and `cross_call_lock`.

## Control Flow
Boot CPU setup starts in `leon_boot_cpus()`: it initializes the IPI mechanism, enables LEON cross-call/ticker/IPI IRQs on the boot CPU, configures timer broadcast, and enables cache snooping. `leon_boot_one_cpu()` prepares per-CPU context-table state, clears the target CPU IRQ mask, triggers startup via IRQMP `mpstatus`, and waits for `cpu_callin_map` to indicate the secondary CPU reached `leon_cpu_pre_online()`.

Secondary CPUs configure caches, flush local state, attach to `init_mm`, and spin until the boot CPU sets `smp_commenced_mask`. After all CPUs are online, `leon_smp_done()` builds the CPU rotation list and frees unused trap tables.

IPI work is multiplexed onto a single LEON IRQ. Senders set bits in `struct leon_ipi_work` and force the IPI level. `leonsmp_ipi_interrupt()` dispatches single-call, mask-call, and resched actions. Higher-level function calls use `leon_cross_call()`, which serializes requests, writes arguments into `ccall_info`, fires IPIs, and waits for every target CPU to mark entry and completion.

## Dependencies
- LEON IRQMP registers and helpers from `leon_kernel.c`/LEON headers.
- Generic SPARC SMP globals such as `current_set`, `cpu_callin_map`, `trapbase_cpu*`, and `sparc32_ipi_ops`.
- Cache/TLB flush hooks in `local_ops`.

## Integration Points
- Depends on timer and IRQ configuration established by `leon_kernel.c`.
- Overrides `sparc32_ipi_ops` in `leon_init_smp()`.
- Patches trap-table entries so LEON IPIs branch to LEON-specific handlers.

## Risks
- SMP correctness depends on hardware snooping and IRQ broadcast support; the file explicitly `BUG()`s if required broadcast support is missing on multi-CPU systems.
- Cross-call state is global and serialized, so any missed completion bit can stall the caller indefinitely.
- Trap-table self-modification and cache flushing are architecture-sensitive and failure-prone.

## Test/Build Signals
- Only meaningful on `CONFIG_SMP` LEON builds.
- Runtime logs around CPU count, IPI IRQ, and secondary startup provide immediate bring-up signals.
- Successful cross-call and reschedule behavior is the functional verification path rather than standalone unit tests.
