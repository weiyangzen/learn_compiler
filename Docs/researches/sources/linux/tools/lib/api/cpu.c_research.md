# Research: sources/linux/tools/lib/api/cpu.c

## Purpose
This file implements a single libapi CPU helper that reports the maximum CPU frequency for an online CPU by reading sysfs.

## Important APIs/Data Structures
- Public function: `cpu__get_max_freq(unsigned long long *freq)`.
- Uses `sysfs__read_int()` to read `devices/system/cpu/online` into an integer CPU id.
- Uses `sysfs__read_ull()` to read `devices/system/cpu/cpu%d/cpufreq/cpuinfo_max_freq`.
- Uses `PATH_MAX` through `fs/fs.h` for temporary path storage.

## Control Flow
1. Read the `online` CPU sysfs entry into `cpu`.
2. Format the cpufreq path for that CPU.
3. Read the max frequency as an unsigned long long and return the libapi filesystem helper status.

## Dependencies
- `cpu.h` for the public declaration.
- `fs/fs.h` for sysfs helpers and `PATH_MAX` fallback.
- A mounted sysfs and a cpufreq `cpuinfo_max_freq` entry.

## Integration Points
- Exposes CPU frequency data to tools that link `libapi.a`.
- Relies on `fs.c` sysfs mountpoint discovery and environment override behavior.
- The header `cpu.h` is installed by the libapi makefile.

## Risks
- `devices/system/cpu/online` is often a CPU-list string such as `0-7`; parsing it with `atoi()` through `sysfs__read_int()` yields `0`, which works for common systems but ignores the full list semantics.
- Systems without cpufreq or without `cpuinfo_max_freq` return an error.
- No validation checks whether the selected CPU is actually online after path construction.

## Test/Build Signals
- Build signal: compiles as part of `libapi.a`.
- Runtime success returns `0` and fills `freq`; missing sysfs/cpufreq returns negative or `-1` through helper paths.
- Can be smoke-tested by comparing against `/sys/devices/system/cpu/cpu0/cpufreq/cpuinfo_max_freq` on a cpufreq-enabled system.
