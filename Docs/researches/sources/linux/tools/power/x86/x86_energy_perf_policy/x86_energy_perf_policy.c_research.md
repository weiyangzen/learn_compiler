# Research: sources/linux/tools/power/x86/x86_energy_perf_policy/x86_energy_perf_policy.c

## Purpose
This utility reads and updates Intel x86 energy/performance controls, including Energy Performance Bias, Hardware P-states request fields, turbo enablement, package-level HWP requests, SoC power slider parameters, and platform profiles. It can operate read-only by default or write selected settings across CPU or package scopes.

## Important APIs/Data Structures
Key structures are `struct msr_hwp_cap` and `struct msr_hwp_request`, which model HWP capability and request MSR fields. Global update flags such as `update_epb`, `update_hwp_min`, `update_hwp_max`, `update_turbo`, and `update_platform_profile` drive execution. CPU/package selection uses dynamic `cpu_set_t` sets plus `pkg_present_set` and `first_cpu_in_pkg`. Hardware access flows through `get_msr()`, `put_msr()`, `read_sysfs()`, `write_sysfs()`, `read_hwp_request_msr()`, and `write_hwp_request_msr()`.

## Control Flow
`main()` selects a base CPU, probes `/dev/cpu/N/msr` or Android-style `/dev/msrN`, discovers CPUs and packages from `/proc/stat` and topology sysfs, performs early CPUID feature detection, parses options, validates features, optionally enables HWP, and then either prints current state or applies updates. CPU updates run EPB sysfs writes, cpufreq sysfs limit writes, and MSR writes in that order. Package updates write `MSR_HWP_REQUEST_PKG` through the first CPU in each package.

## Dependencies
The tool depends on x86 CPUID, MSR device files, sysfs CPU topology, cpufreq sysfs when present, Intel MSR definitions from `MSRHEADER`, libc CPU affinity macros, and privileged access for writes.

## Integration Points
It integrates with Linux CPU power sysfs paths under `/sys/devices/system/cpu`, `processor_thermal_soc_slider`, and `/sys/class/platform-profile`. It expects the `msr` kernel module/device interface and uses kernel-defined MSR bit macros.

## Risks
Writes can affect power policy system-wide and may fail or be clipped by firmware or `intel_pstate`. Package bitsets are limited by `MAX_PACKAGES` and `unsigned long long`. The parser accepts legacy positional EPB policy values, increasing ambiguity. Running in virtual machines is explicitly rejected after MSR read failures if `/proc/cpuinfo` reports a hypervisor.

## Test/Build Signals
Build coverage comes from the companion Makefile. Runtime signals include version output, debug old/new MSR prints, read-only dumps of EPB/HWP/package status, and hard `err()`/`errx()` exits on unsupported hardware, missing MSR devices, invalid CPU/package selections, or unsafe HWP bounds.
