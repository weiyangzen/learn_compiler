# Research: sources/linux/tools/power/cpupower/utils/helpers/amd.c

## Purpose
This x86-only helper implements AMD-specific pstate, boost, and performance-limit support for cpupower. It decodes hardware pstate MSRs, reads legacy PCI boost state data, detects AMD pstate boost behavior, and prints AMD pstate performance/frequency limits.

## Important APIs/Data Structures
`union core_pstate` overlays several AMD pstate MSR formats. Public helpers include `decode_pstates`, `amd_pci_get_num_boost_states`, `amd_pstate_boost_init`, and `amd_pstate_show_perf_and_freq`. Internal tables map AMD pstate sysfs value IDs to file names such as `amd_pstate_highest_perf` and `amd_pstate_max_freq`.

## Control Flow
`decode_pstates` checks AMD hardware pstate capability, reads the pstate limit MSR, iterates enabled pstate MSRs, computes core frequency from family-specific fields, and fills a caller-provided array. Legacy boost detection reads PCI device 0:18.4 register `0x15c`. AMD pstate boost detection compares highest performance to ACPI nominal performance and compares cpufreq max against AMD pstate max frequency. The print function emits highest, nominal, lowest nonlinear, lowest, and preferred-core fields.

## Dependencies
It is compiled only for i386/x86_64. It depends on MSR helpers, PCI helpers/libpci, libcpufreq, `acpi_cppc.h`, `cpupower_cpu_info`, cpufreq sysfs table reads, and `print_speed`.

## Integration Points
`cpufreq-info.c` uses `decode_pstates` for AMD boost state reporting and `amd_pstate_show_perf_and_freq` for `--performance`. `misc.c` and `cpuid.c` set the capability bits that determine these paths.

## Risks
The implementation assumes specific AMD families and MSR layouts; new families can require updated bitfield decoding. Allocation is not involved, but MSR and PCI reads require root and hardware support. `amd_pstate_boost_init` does not check errors from cpufreq/ACPI reads before comparing values, so missing sysfs data can produce misleading support state.

## Test/Build Signals
Build requires x86, libpci, ACPI CPPC helper symbols, and cpufreq helper symbols. Runtime tests should cover AMD family 0x12/0x14 PCI boost, family 0x17+ MSR boost, AMD pstate active/passive modes, and systems without MSR access.
