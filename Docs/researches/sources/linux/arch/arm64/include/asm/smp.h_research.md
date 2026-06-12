# Research: sources/linux/arch/arm64/include/asm/smp.h

## Purpose
This header defines arm64 SMP boot-state constants, logical CPU mapping interfaces, IPI identifiers, and low-level secondary CPU lifecycle entry points.

## Important APIs/data structures
Important definitions include CPU boot-status constants (`CPU_BOOT_SUCCESS`, `CPU_KILL_ME`, `CPU_STUCK_IN_KERNEL`, `CPU_PANIC_KERNEL`, and stuck-reason bits), `raw_smp_processor_id()`, `__cpu_logical_map[]`, `cpu_logical_map()`, `set_cpu_logical_map()`, `enum ipi_msg_type`, `set_smp_ipi_range_percpu()`, `secondary_start_kernel()`, `struct secondary_data`, `secondary_data`, `__early_cpu_boot_status`, wakeup/IPI hooks, `cpu_die()`, `cpu_die_early()`, `cpu_park_loop()`, `update_cpu_boot_status()`, and `cpu_panic_kernel()`.

## Control flow
The header encodes the lifecycle of secondary CPUs during bring-up and teardown. Secondary CPUs report status through `secondary_data.status`; `update_cpu_boot_status()` writes the value and executes `dsb(ishst)` so the boot CPU sees it. Fatal mismatch paths use `cpu_panic_kernel()`, which records `CPU_PANIC_KERNEL` and parks forever in a `wfe(); wfi();` loop. Wakeup IPI support is either declared for ACPI parking-protocol builds or compiled into a `BUILD_BUG()` stub otherwise.

## Dependencies
It depends on thread-info, cpumask, and thread/task definitions from Linux headers and on arm64 barrier/wait instructions available through surrounding include context.

## Integration points
CPU bring-up, hotplug, crash-stop handling, kexec/hibernate safety checks, and IPI delivery all use this header. `asm/smp_plat.h` builds logical-index lookup on top of the mapping defined here.

## Risks
This is low-level SMP control code. Ordering bugs around boot-status publication or incorrect logical-map assignment can strand CPUs during boot. The comments around CPUs stuck in kernel text show that some failure modes have long-lived memory-layout consequences.

## Test/build signals
Runtime validation comes from SMP boot, hotplug, crash-stop, and failure-path behavior. The `BUILD_BUG()` stub for unsupported wakeup-IPIs is an explicit compile-time signal when the wrong API is used in a non-ACPI-parking build.
