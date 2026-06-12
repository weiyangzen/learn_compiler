# Research: sources/linux/drivers/soc/qcom/qcom_stats.c

## Purpose
`qcom_stats.c` exposes Qualcomm RPM/RPMh sleep and DDR statistics through debugfs. It reads low-power counters from MMIO message RAM and, for subsystem stats, from SMEM items. On newer SoCs it can send a QMP request to AOSS before reading DDR statistics so firmware refreshes duration fields.

## Important APIs/Data Structures
`struct stats_config` is the per-compatible configuration: base sleep-stats offset, DDR-stats offset, record count, appended-vote availability, dynamic offset behavior, and whether subsystem stats come from SMEM. `struct sleep_stats`, `struct appended_stats`, and `struct ddr_stats_entry` model the data read from firmware-owned memory. `subsystems[]` maps debugfs file names to SMEM item IDs and host PIDs.

The show callbacks are `qcom_soc_sleep_stats_show()`, `qcom_subsystem_sleep_stats_show()`, and `qcom_ddr_stats_show()`. `qcom_print_stats()` normalizes accumulated sleep duration by adding current time when the subsystem is still asleep.

## Control Flow
Probe selects a `stats_config` from OF match data, maps resource 0, allocates per-record `stats_data`, optionally obtains a QMP handle if a `"qcom,qmp"` phandle exists, creates `debugfs/qcom_stats`, and then creates subsystem, SoC sleep, and DDR stat files according to the config. RPM targets may read the stats offset dynamically from `RPM_DYNAMIC_ADDR`; RPMh targets use fixed offsets. DDR stats are exposed only if the magic key matches.

Opening a debugfs file runs a seq-file show function. SoC sleep files copy one `sleep_stats` record from MMIO and optionally appended client votes. Subsystem files look up the SMEM item at read time because firmware may allocate it lazily. DDR reads validate the entry count, optionally send `{class: ddr, action: freqsync}` over QMP, copy entries, and print LPM or frequency records based on encoded bits in `name`.

## Dependencies
The driver uses platform probing, OF match data, MMIO, debugfs/seq_file, ARM arch timer counters, SMEM access from `smem.c`, and AOSS QMP helpers from `qcom_aoss.c`. It does not own the firmware data layouts; it only interprets them.

## Integration Points
The debugfs directory is the user-visible integration point. SMEM integration provides per-subsystem sleep stats for modem, DSP, GPU/display, APSS, and related islands. QMP integration keeps newer DDR stats current. Compatible strings distinguish legacy RPM stats from RPMh stats and older fixed-offset variants.

## Risks
The driver trusts firmware-provided MMIO layouts and record names; wrong offsets or record counts produce misleading output or `-EINVAL`. The global `qcom_stats_qmp` is shared at file scope, so only one active stats device is expected. Failure to acquire a required QMP phandle defers or fails probe, while missing optional QMP is ignored. Debugfs errors are generally not fatal except by implication; files may be absent if magic keys or config fields do not match.

## Test/Build Signals
The driver registers at `late_initcall(qcom_stats_init)` and removes debugfs recursively. Build coverage includes SMEM and QMP headers plus arch timer support. Runtime signals are a populated `debugfs/qcom_stats` tree, readable sleep-stat files with counters and timestamps, optional DDR stat output, and successful QMP freqsync on newer platforms. No direct unit tests are present.
