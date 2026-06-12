# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_llc.c

## Purpose
`intel_llc.c` configures ring/IA frequency relationships on LLC-capable integrated platforms. Its main job is to program the PCU frequency table so GPU frequency changes select appropriate ring or CPU reference frequencies for memory bandwidth.

## Important APIs/Data Structures
- `struct ia_constants` holds min/max GPU frequency, minimum ring frequency, and maximum IA frequency.
- `intel_llc_enable()` programs the frequency table through `gen6_update_ring_freq()`.
- `intel_llc_disable()` is currently a no-op.
- Internal helpers read CPU max frequency, RPS min/max raw GPU frequency, DDR-derived minimum ring frequency, and calculate per-GPU-frequency IA/ring ratios.

## Control Flow
Enable flow calls `gen6_update_ring_freq()`, which first rejects non-LLC or discrete platforms. It gathers constants from cpufreq, DCLK, and RPS, verifies the frequency range is sane, then iterates from max GPU frequency down to min GPU frequency. For each value it computes IA and ring ratios using generation-specific formulas and writes them to the PCU with `GEN6_PCODE_WRITE_MIN_FREQ_TABLE`.

## Dependencies
The file depends on cpufreq/tsc for CPU frequency, RPS state for GPU frequency bounds, uncore register reads, pcode writes, MCHBAR/DCLK definitions, and platform predicates for generation-specific formulas.

## Integration Points
The `intel_gt` owns `struct intel_llc`; the enable/disable functions are called by GT power/initialization paths. It integrates with RPS because the GPU frequency table must correspond to RPS min/max raw frequencies. The programmed table influences memory/ring behavior for workloads submitted through all engines.

## Risks
Incorrect frequency calculations can under-provision ring bandwidth or request invalid PCU ratios. Missing cpufreq policy falls back to `tsc_khz`, which may be less precise. The descending loop relies on `max_gpu_freq > min_gpu_freq` to avoid underflow. Discrete GPU or non-LLC platforms must remain rejected.

## Test/Build Signals
Build requires pcode, RPS, and MCHBAR symbols. Runtime signals include successful `snb_pcode_write()` calls during GT enable and absence of bandwidth or power regressions on Gen6+ integrated platforms. Conditional selftests include `selftest_llc.c`.
