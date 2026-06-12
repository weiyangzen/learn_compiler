# Research: sources/linux/tools/power/cpupower/lib/cpuidle.h

## Purpose

`cpuidle.h` declares the public libcpupower cpuidle query and control APIs.

## Important APIs and Data Structures

It declares per-state disabled status, disable/enable control, latency, residency, usage, time, name, description, state count, global governor, and driver getters.

## Control Flow

The header has no runtime flow; callers invoke these functions against CPU and idle-state indexes, with state 0 corresponding to the first exported idle state rather than C0.

## Dependencies

It depends on `cpuidle.c` for implementation and kernel cpuidle sysfs support at runtime.

## Integration Points

The header is installed for libcpupower consumers and used by cpupower idle utilities and bindings.

## Risks

Ownership of returned strings is not spelled out in the header. Disable status/control return values are sentinel-coded and must be interpreted carefully.

## Test and Build Signals

Signals include public applications compiling against the header and runtime results matching `/sys/devices/system/cpu/*/cpuidle` files.
