# Research: sources/linux/arch/sparc/kernel/cpu.c

## Purpose
Identifies the running SPARC CPU/FPU/PMU type, exposes `/proc/cpuinfo` data, and tracks certain SPARC64 parity-error counters.

## Important APIs/Data Structures
- `DEFINE_PER_CPU(cpuinfo_sparc, __cpu_data)` exports per-CPU hardware data storage.
- `set_cpu_and_fpu()` maps implementation/version IDs onto descriptive CPU/FPU/PMU strings using the large `manufacturer_info` table.
- `show_cpuinfo()` formats architecture-specific `/proc/cpuinfo` output for 32-bit and 64-bit builds.
- `cpuinfo_op` provides the seq_file operations used by procfs.
- `cpu_type_probe()` runs at `early_initcall` time to detect the CPU family, with a separate `sun4v_cpu_probe()` path for hypervisor-based systems.

## Control Flow
Early boot probes either `get_psr()` on 32-bit systems or `%ver`/sun4v chip identifiers on 64-bit systems, then resolves human-readable CPU/FPU/PMU names. Later, procfs iteration uses a single-entry seq_file to emit those strings along with PROM version, CPU counts, MMU/SMP info, and for SPARC64 the parity trap counters updated by low-level trap code. Unknown identifiers are logged and mapped to fallback strings rather than failing.

## Dependencies
Depends on PROM state, per-CPU data structures, chip-type globals such as `sun4v_chip_type` and `tlb_type`, MMU/SMP helper functions, and trap-side globals `dcache_parity_tl1_occurred`/`icache_parity_tl1_occurred`.

## Integration Points
Central integration point for arch identification, `/proc/cpuinfo`, per-CPU data export, and parity-report visibility. Other subsystems consume `sparc_pmu_type` and exported `__cpu_data`.

## Risks
The identification tables are broad and historically layered; missing new implementations degrades observability. The code also bridges many architecture variants, so assumptions valid for sun4u can be wrong on sun4v or LEON.

## Test/Build Signals
Build signal is unconditional inclusion of `cpu.o` in the arch Makefile. Runtime signals include correct `/proc/cpuinfo` content, successful early probe, and accurate PMU naming.
