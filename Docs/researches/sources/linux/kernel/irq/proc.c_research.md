# Research: sources/linux/kernel/irq/proc.c

## Purpose
`proc.c` implements procfs visibility and control for IRQs. It creates `/proc/irq`, per-IRQ directories, affinity control files, spurious interrupt counters, handler subdirectories, default affinity controls, and the generic `/proc/interrupts` seq output.

## Important APIs/Data Structures
- Global `root_irq_dir` stores the `/proc/irq` directory.
- Registration APIs: `init_irq_proc()`, `register_irq_proc()`, `unregister_irq_proc()`, `register_handler_proc()`, and `unregister_handler_proc()`.
- SMP affinity proc handlers show and write `smp_affinity`, `smp_affinity_list`, `affinity_hint`, `effective_affinity`, `effective_affinity_list`, `node`, and `default_smp_affinity`.
- `show_interrupts()` renders generic `/proc/interrupts` rows when `CONFIG_GENERIC_IRQ_SHOW` is enabled.
- Per-descriptor data read includes action names, chip names, hwirq, kstat per-CPU counts, trigger level/edge, hidden status, pending affinity masks, and spurious counters.

## Control Flow
Initialization creates `/proc/irq`, the default affinity file, then registers directories for all existing descriptors. A descriptor directory is created lazily when a handler is installed if it was not already present; SMP builds add affinity files with write permission only when user affinity is allowed. Affinity writes parse either bitmap or list syntax, reject requests without an online CPU unless the architecture can auto-select affinity, and call `irq_set_affinity()`. Handler directories are created under the IRQ directory only when action names are unique. `/proc/interrupts` iterates descriptor numbers, prints a CPU header, skips hidden/chained/inactive descriptors, snapshots counts per online CPU, and prints chip/domain/action details under descriptor locking.

## Dependencies
The file depends on procfs, seq_file, cpumask parsing/printing, IRQ descriptor lookup and locking, affinity APIs from `manage.c`, sparse IRQ locking rules documented in comments, kstat IRQ counters, and optional generic effective affinity masks.

## Integration Points
`manage.c` calls proc registration when actions are installed and removed. Userspace tools and administrators read `/proc/interrupts`, inspect `/proc/irq/<irq>/spurious`, and tune affinities through `/proc/irq/<irq>/smp_affinity*`. Architecture code can extend `/proc/interrupts` through weak `arch_show_interrupts()`.

## Risks
The file relies on procfs removal ordering to protect per-IRQ file operations against descriptor teardown. `/proc/interrupts` is less directly protected and must use RCU/descriptor locking carefully. Affinity writes can make systems unstable if all online CPUs are removed, so they are rejected. Handler proc directory names must be unique per IRQ, otherwise no handler directory is created for duplicates.

## Test/Build Signals
Build coverage depends on `CONFIG_SMP`, `CONFIG_GENERIC_IRQ_EFFECTIVE_AFF_MASK`, `CONFIG_GENERIC_IRQ_SHOW`, and `CONFIG_GENERIC_IRQ_SHOW_LEVEL`. Runtime signals include expected `/proc/irq/<irq>` files after `request_irq()`, successful affinity writes reflected in proc output, correct `/proc/interrupts` formatting across online CPUs, and proc entries disappearing before descriptors are freed.
