# Research: sources/linux/tools/power/cpupower/lib/cpupower.h

## Purpose

`cpupower.h` declares shared libcpupower topology and CPU online APIs.

## Important APIs and Data Structures

`CPULIST_BUFFER` sizes the per-core CPU list string. `struct cpupower_topology` stores core/package/thread counts and an allocated `core_info` array. `struct cpuid_core_info` stores package, core, CPU id, `core_cpu_list`, and online flag. Functions are `get_cpu_topology()`, `cpu_topology_release()`, and `cpupower_is_cpu_online()`.

## Control Flow

The header has no executable flow; it defines that `get_cpu_topology()` allocates resources later released by `cpu_topology_release()`.

## Dependencies

It supports C++ callers through `extern "C"` and depends on implementation in `cpupower.c`.

## Integration Points

The header is installed for applications and included by cpupower utilities and Python binding tests.

## Risks

The fixed CPU list buffer can be too small for multi-digit or range-heavy CPU lists. Callers must release topology data exactly once.

## Test and Build Signals

Signals include C/C++ consumer builds and runtime topology output with valid package/core/online information.
