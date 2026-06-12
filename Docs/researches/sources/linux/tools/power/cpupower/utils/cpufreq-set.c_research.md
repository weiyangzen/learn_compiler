# Research: sources/linux/tools/power/cpupower/utils/cpufreq-set.c

## Purpose
This file implements `cpupower frequency-set`, the write command for cpufreq policy and fixed-frequency changes. It parses user frequency values, validates mutually exclusive options, applies settings to selected CPUs, and optionally expands the selection to related CPUs.

## Important APIs/Data Structures
The command entry is `cmd_freq_set`. It uses `struct cpufreq_policy` for min/max/governor changes and `string_to_frequency` to normalize values with units from Hz through THz into kHz. It calls `cpufreq_set_frequency`, `cpufreq_modify_policy_min`, `cpufreq_modify_policy_max`, `cpufreq_modify_policy_governor`, `cpufreq_set_policy`, and `cpufreq_get_related_cpus`.

## Control Flow
Argument parsing records one or more policy changes or a single fixed frequency. `--freq` is rejected when combined with min/max/governor changes, duplicate parameters are rejected, and at least one change is required. With no CPU mask it targets all CPUs. With `--related`, it queries each selected CPU's related-cpus list and adds those CPUs to `cpus_chosen`. It then snapshots online/offline state, iterates selected online CPUs, and applies either a fast single-policy change or a full policy replacement.

## Dependencies
The file depends on libcpufreq, libcpuidle includes indirectly for build context, cpupower helper globals, bitmask functions from `helpers.h`, and CPU online reporting from helper code. Actual writes require root access, enforced by `cpupower.c` before dispatch.

## Integration Points
`cpupower.c` maps `frequency-set` to `cmd_freq_set` and marks it root-only. `misc.c` supplies CPU state collection and offline CPU printing. The command shares the global CPU mask with all other cpupower subcommands.

## Risks
`string_to_frequency` is custom parsing code with subtle rounding and bounds behavior. Governor names are copied into a local stack buffer and stored in `new_pol.governor`, which is safe only because all policy writes happen before return. The related-CPU list freeing has the same potential non-head pointer issue as other cpufreq list consumers. Write failures are reported generically, so diagnosing unavailable governors or hardware restrictions requires external checks.

## Test/Build Signals
Build should link against libcpufreq write APIs. Runtime tests require root and should include invalid values, duplicate arguments, fixed frequency versus policy changes, `--related` expansion, offline CPUs, and governors that are unavailable. Success can be verified with `cpupower frequency-info --policy` and sysfs cpufreq files.
