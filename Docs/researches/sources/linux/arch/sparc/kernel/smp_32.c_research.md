# Research: sources/linux/arch/sparc/kernel/smp_32.c

## Purpose
This file is the architecture-neutral SMP coordinator for 32-bit SPARC. It selects machine-specific SMP backends, boots secondary CPUs, wires generic scheduler/call-function IPIs onto SPARC handlers, and publishes basic CPU info for `/proc` reporting.

## Important APIs/data structures
- Global state: `cpu_callin_map[]`, `smp_commenced_mask`, `sparc32_ipi_ops`, `smp_penguin_ctable`.
- Boot/setup entry points: `smp_prepare_boot_cpu()`, `smp_setup_cpu_possible_map()`, `smp_prepare_cpus()`, `__cpu_up()`, `smp_cpus_done()`.
- Runtime handlers: `arch_smp_send_reschedule()`, `arch_send_call_function_single_ipi()`, `arch_send_call_function_ipi_mask()`, `smp_resched_interrupt()`, `smp_call_function_single_interrupt()`, `smp_call_function_interrupt()`.
- Secondary CPU path: `smp_callin()`, `sparc_start_secondary()`, `arch_cpu_pre_starting()`, `arch_cpu_pre_online()`.
- Reporting helpers: `smp_store_cpu_info()`, `smp_bogo()`, `smp_info()`.

## Control flow
- Early boot marks the boot CPU possible/present/online in `smp_prepare_boot_cpu()`.
- `smp_prepare_cpus()` enumerates firmware CPUs, stores boot CPU metadata, then dispatches to `smp4m_boot_cpus()`, `smp4d_boot_cpus()`, or `leon_boot_cpus()` based on `sparc_cpu_model`.
- `__cpu_up()` delegates per-CPU bring-up to the model-specific boot helper. On success it sets the CPU bit in `smp_commenced_mask` and waits for `cpu_online(cpu)`.
- Secondary CPUs land in assembly trampoline code, enter `smp_callin()`, then `sparc_start_secondary()`: pre-start cache/TLB cleanup, notifier callback, per-CPU clockevent registration, delay calibration, CPU info population, `set_cpu_online()`, IRQ enable, and idle-loop entry.
- Runtime SMP services route through `sparc32_ipi_ops`, while interrupt-side handlers wrap generic SMP helpers with `irq_enter()/irq_exit()` and increment per-CPU statistics.
- Finalization in `smp_cpus_done()` prints aggregate BogoMIPS and calls the backend-specific “done” hook.

## Dependencies
- Generic Linux SMP/cpu-hotplug infrastructure.
- SPARC machine model globals and helpers from `kernel.h`, `irq.h`, `<asm/oplib.h>`, `<asm/cpudata.h>`, `<asm/timer.h>`.
- Backend-specific functions supplied by `sun4m_smp.c`, `sun4d_smp.c`, and LEON code.

## Integration points
- Couples generic kernel SMP entry points to SPARC-specific trampoline and firmware startup mechanisms.
- Depends on model backends to populate `sparc32_ipi_ops` and implement actual inter-processor signaling.
- Calls `register_percpu_ce()` from the timer subsystem, making timekeeping initialization part of secondary CPU online.
- Feeds `/proc/cpuinfo`-style reporting through `seq_file`.

## Risks
- Unsupported `sparc_cpu_model` values hard-stop with `BUG()`, so platform detection must be exact.
- `smp_send_stop()` is empty here; shutdown semantics are delegated elsewhere or absent on this path.
- Bring-up uses busy waits on firmware and shared state (`cpu_callin_map`, `cpu_online()`), so platform stalls can hang boot.
- CPU identifiers are assumed to fit into `NR_CPUS`; excess CPUs are only warned about during discovery.

## Test/build signals
- The file is compiled only for 32-bit SPARC SMP builds.
- Successful integration is indicated by secondary CPUs reaching `cpu_online_mask`, periodic timer registration per CPU, and working scheduler/call-function IPIs.
- Logging signals include “Entering SMP Mode…”, per-CPU start messages from backends, and the final “Total of X processors activated” banner.
