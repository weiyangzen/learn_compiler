# Research: sources/linux/arch/loongarch/kernel/proc.c

## Purpose
Implements LoongArch `/proc/cpuinfo` sequencing and formatting.

## Important APIs/data structures
- `show_cpuinfo()` prints one logical CPU’s identity, frequency, ISA, features, topology, and watchpoint capabilities.
- `cpuinfo_op` exposes the `seq_operations` used by procfs.
- Uses global CPU metadata from `cpu_data[]`, `cpu_clock_freq`, `const_clock_freq`, and name tables.

## Control flow
- Iteration helpers map `seq_file` positions directly to CPU IDs.
- For each online CPU, the formatter prints system type once for CPU0, then emits topology fields, clock rate, BogoMIPS, TLB size, address sizes, ISA levels, feature flags, and hardware watchpoint details.
- Frequency values are scaled with `do_div()` before display.

## Dependencies
- CPU identification/setup state from `setup.c`, `time.c`, and architecture CPU feature tables.
- Procfs/seq_file core.

## Integration points
- User-visible proc output is a summary view over CPU probing, feature detection, and SMP topology initialization.

## Risks
- Output correctness depends on earlier CPU probing and topology population; this file does no validation itself.
- Formatting changes can affect user-space parsers even though `/proc/cpuinfo` is nominally informational.

## Test/build signals
- Direct signal is `/proc/cpuinfo` content on LoongArch systems, especially per-CPU feature lists and MHz values.
