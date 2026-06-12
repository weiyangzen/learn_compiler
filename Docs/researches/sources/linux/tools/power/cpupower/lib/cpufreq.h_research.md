# Research: sources/linux/tools/power/cpupower/lib/cpufreq.h

## Purpose

`cpufreq.h` is the public libcpupower header for querying and changing Linux cpufreq policy and statistics.

## Important APIs and Data Structures

It defines `struct cpufreq_policy`, linked-list node types for governors, frequencies, affected CPUs, and stats, and declares all cpufreq getter, put/free, and setter functions. It also defines `cpufreq_get(cpu)` as the kernel-current-frequency getter.

## Control Flow

The header has no executable flow; it specifies ownership rules where returned strings, policies, and lists must be released with matching `put` functions.

## Dependencies

It is C/C++ compatible via `extern "C"` and depends on the implementation in `cpufreq.c` plus kernel cpufreq sysfs availability at runtime.

## Integration Points

The header is installed for userspace applications and included by cpupower utilities, benchmark code, and bindings.

## Risks

The API returns zero for several failure cases where zero may not carry detailed diagnostics. Callers must follow the paired free functions to avoid leaks.

## Test and Build Signals

Signals include public consumers compiling in C and C++, correct shared-library symbol resolution, and API calls matching documented ownership behavior.
