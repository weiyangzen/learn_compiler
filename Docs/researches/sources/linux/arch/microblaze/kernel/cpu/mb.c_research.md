# Research: sources/linux/arch/microblaze/kernel/cpu/mb.c

## Purpose
Implements the MicroBlaze `/proc/cpuinfo` seq-file view using the global `cpuinfo` structure.

## Important APIs/Data Structures
`show_cpuinfo()` formats CPU family, FPGA family, hardware version, clock rate, BogoMIPS, instruction features, MMU/cache properties, exception flags, debug support, user PVR values, and page size. `cpuinfo_op` exposes the seq operations with `c_start`, `c_next`, `c_stop`, and `show`.

## Control Flow
`show_cpuinfo()` first resolves numeric FPGA family and CPU version codes through the shared lookup tables from `cpuinfo.c`, defaulting to `"Unknown"`. It then emits multiple `seq_printf()` blocks reflecting instruction features, caches, write-back vs write-through policy, exception bits, and debug registers. The seq iterators are trivial: they expose up to `NR_CPUS` entries even though the output is effectively based on the single global MicroBlaze CPU description.

## Dependencies
Depends on `asm/cpuinfo.h`, `asm/pvr.h`, seq-file helpers, and globals such as `loops_per_jiffy` and `cpuinfo`.

## Integration Points
Connected to procfs via `cpuinfo_op` from the wider architecture proc setup. It is the human-readable endpoint for the low-level CPU/PVR setup logic.

## Risks
The code assumes a single shared CPU description and does not distinguish heterogenous CPUs. If lookup tables lag new FPGA families or version codes, output falls back to `"Unknown"`.

## Test/Build Signals
Runtime signal is the formatted `/proc/cpuinfo` content. Build signal is linkage through `kernel/cpu/Makefile`.
