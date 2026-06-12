# Research: sources/linux/arch/mips/kernel/proc.c

## Purpose
This file implements MIPS `/proc/cpuinfo` reporting. It formats CPU, cache, timer, ISA, and machine-identification information for each online CPU and exposes a notifier hook so platform code can append extra architecture-specific details.

## Important APIs/data structures
- `register_proc_cpuinfo_notifier()` and `proc_cpuinfo_notifier_call_chain()`: extension mechanism for additional `/proc/cpuinfo` content.
- `show_cpuinfo(struct seq_file *m, void *v)`: main formatter for one CPU entry.
- Sequence helpers `c_start`, `c_next`, `c_stop`.
- Global counters `vced_count` and `vcei_count` for cache exception reporting.
- `proc_cpuinfo_chain`: raw notifier head used during formatting.

## Control flow
The seq-file iterator enumerates CPU slots and skips offline CPUs under SMP. `show_cpuinfo()` prints global system type/machine name for CPU0, then per-CPU identity, BogoMIPS, ISA and feature flags, cache/TLB details, and exception counters. Near the end it invokes the notifier chain so board or platform code can append more lines before the seq record completes.

## Dependencies
The file depends on MIPS CPU feature tables, `cpu_data[]`, PROM helpers such as `get_system_type()` and `mips_get_machine_name()`, and the seq-file/proc interfaces from the core kernel.

## Integration points
It integrates with procfs through the seq-file interface and with platform code through the raw notifier chain. It also consumes early-boot CPU probing output stored elsewhere in the architecture layer.

## Risks
The data is read-mostly and boot-initialized, so the main risks are stale assumptions about feature flags or formatting drift when CPU structures change. Because the notifier chain is unlocked after boot-time registration assumptions, misuse by late code could be fragile.

## Test/build signals
Build success requires `cpu_data` field names and feature macros to remain valid. Runtime signals are coherent `/proc/cpuinfo` output across uniprocessor and SMP systems, plus correct machine-name display when PROM/device-tree code populates it.
