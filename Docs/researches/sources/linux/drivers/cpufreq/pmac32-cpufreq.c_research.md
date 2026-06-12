# Research: sources/linux/drivers/cpufreq/pmac32-cpufreq.c

## Purpose
This is the 32-bit PowerMac cpufreq driver. It supports several Apple PowerPC laptop/desktop families that only expose two firmware-defined speed states, but the hardware switching mechanism varies by machine and CPU type.

## Important APIs/data structures
- Global frequencies `low_freq`, `hi_freq`, `cur_freq`, and `sleep_freq` define the two-state model.
- Function pointers `set_speed_proc` and `get_speed_proc` abstract multiple hardware mechanisms: PMU-driven switching, GPIO-controlled slewing, DFS on 7447A, and PLL control on 750FX.
- `pmac_cpu_freqs[]` is the two-entry cpufreq table (`CPUFREQ_HIGH` and `CPUFREQ_LOW`).
- Important helpers include `do_set_cpu_speed()`, `pmu_set_cpu_speed()`, `gpios_set_cpu_speed()`, `dfs_set_cpu_speed()`, and the machine-specific init helpers.

## Control flow
- `pmac_cpufreq_setup()` runs at module init, skips entirely if `nocpufreq` is on the kernel command line, finds CPU0's OF node and current clock, detects the supported machine/CPU style, and selects the proper switching backend.
- Depending on machine type it initializes GPIO addresses, PMU mode, DFS, or 750FX PLL support, computes `low_freq`/`hi_freq`, fills the cpufreq table, and registers the cpufreq driver.
- `pmac_cpufreq_target()` delegates to `do_set_cpu_speed()`, then updates `ppc_proc_freq`.
- Suspend forces high speed on non-PMU systems before sleep; resume re-reads or reasserts the intended post-sleep speed and restores `ppc_proc_freq`.

## Dependencies
- PowerPC PMU/ADB infrastructure, Open Firmware node/property parsing, PowerMac feature calls, GPIO register semantics, low-level assembly helpers, and cpufreq core.

## Integration points
- Uses several architecture-global hooks and variables such as `ppc_proc_freq`.
- Its policy is intentionally marked `CPUFREQ_NO_AUTO_DYNAMIC_SWITCHING` by default, with the 7447A path explicitly relaxing that.
- Machine detection is tied to OF compatibility strings and CPU PVR values.

## Risks
- The file itself notes architectural cleanup debt; many unrelated hardware families share one driver and many globals.
- Power sequencing is platform-specific and often voltage-sensitive, especially in PMU/GPIO/DFS paths.
- Suspend/resume correctness depends on forcing a safe pre-sleep state and on reliable post-resume speed reestablishment.

## Test/build signals
- Probe/setup logs report registration plus low/high/boot MHz values, which are the main runtime validation output.
- Machine-specific branches in `pmac_cpufreq_setup()` are the highest-value logic to exercise.
- Correct updates to `ppc_proc_freq` and suspend/resume behavior are essential integration checks.
