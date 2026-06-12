# Research: sources/linux/arch/x86/kernel/cpu/debugfs.c

## Purpose
`debugfs.c` exposes internal x86 CPU topology state through debugfs. It is a diagnostic surface for per-CPU topology IDs and for the system-wide topology-domain layout that `common.c` and topology code derive during CPU initialization.

## Important APIs/Data Structures
- `cpu_debug_show()` renders one CPU’s `struct cpuinfo_x86` topology fields from the per-CPU `cpu_info` array.
- `dom_debug_show()` renders the aggregate topology-domain geometry from `x86_topo_system`.
- `dfs_cpu_ops` and `dfs_dom_ops` are the simple `seq_file`-backed file operations used by debugfs.
- `cpu_init_debugfs()` is the late-init registration function.

## Control Flow
- At late init, `cpu_init_debugfs()` creates `arch_debugfs_dir/topo`, then creates a `domains` file plus one file per possible CPU under `topo/cpus/`.
- Reading a per-CPU file calls `cpu_debug_open()` and then `cpu_debug_show()`, which prints online state first, bails out if that CPU was never initialized, and otherwise emits APIC/package/die/core/cache IDs and package-wide topology counters.
- Reading `domains` calls `dom_debug_show()`, which walks all topology domains from SMT through package, multiplies thread counts cumulatively, and prints each domain’s shift and size.

## Dependencies
- Depends on debugfs, seq_file helpers, APIC/topology definitions, per-CPU `cpu_info`, and exported topology counters such as `__num_threads_per_package` from `common.c`.
- Uses `get_topology_cpu_type_name()` and `x86_topo_system`, so it assumes the topology code has already populated those structures.

## Integration Points
- The file is a read-only observability layer over topology state set elsewhere, primarily by `common.c` and the x86 topology subsystem.
- Useful for debugging cache-share IDs, logical package/core numbering, and domain shift calculations that also influence scheduler and cacheinfo behavior.

## Risks
- debugfs is non-stable by design, so userspace tooling should treat this output as diagnostic rather than contractual ABI.
- Per-CPU files are created for all possible CPUs, not just online ones, so readers must interpret empty/uninitialized outputs correctly.
- Any mismatch between displayed counters and actual topology behavior usually indicates a bug elsewhere; this file does not validate the underlying data.

## Test/Build Signals
- Build/runtime availability depends on debugfs support and a populated `arch_debugfs_dir`.
- Validation signals are the presence of `topo/domains` and `topo/cpus/<id>` entries and consistency between printed IDs, online state, and known package/core/cache topology on the running system.
