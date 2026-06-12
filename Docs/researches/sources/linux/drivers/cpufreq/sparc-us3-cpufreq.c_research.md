# Research: sources/linux/drivers/cpufreq/sparc-us3-cpufreq.c

## Purpose
- Implements cpufreq for UltraSPARC-III-family CPUs by switching Safari configuration register dividers.

## Important APIs/Data Structures
- `struct us3_freq_percpu_info`: per-CPU frequency table storage.
- `read_safari_cfg()`, `update_safari_cfg()`, and `get_current_freq()`.
- Divider encodings `SAFARI_CFG_DIV_1`, `_DIV_2`, and `_DIV_32`.

## Control Flow
- `us3_freq_init()` checks SPARC implementation IDs, allocates per-CPU table storage, and registers the driver.
- `us3_freq_cpu_init()` derives the three available frequencies from the CPU clock tick and publishes them in the cpufreq table.
- `us3_freq_target()` maps the cpufreq table index to a Safari divider and uses `smp_call_function_single()` to update the target CPU's configuration register.
- Exit restores divider 1 and frees the tables.

## Dependencies
- SPARC64 ASI Safari configuration access.
- SMP helpers and clock-tick discovery.

## Integration Points
- Registers as `"UltraSPARC-III"`.
- Uses a straightforward cpufreq table and `.target_index` path.

## Risks
- The divisor set is tiny and hardware-specific; no extra validation exists beyond hard-coded index mapping.
- Because the target path writes the Safari config register directly, platform-specific errata would have to be handled here, but none are encoded.

## Test/Build Signals
- Module init requires `tlb_type` to be `cheetah`/`cheetah_plus` and validates manufacturer/implementation IDs.
- Transition latency is set to `0`.
