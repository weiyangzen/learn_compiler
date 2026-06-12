# Research: sources/linux/include/linux/cgroup_subsys.h

## Purpose
Lists all cgroup subsystems through repeated `SUBSYS(name)` macro invocations, letting includers generate enums, extern declarations, static keys, or subsystem tables from one authoritative list.

## Important APIs/Data Structures
- Emits subsystem names such as `cpuset`, `cpu`, `cpuacct`, `io`, `memory`, `devices`, `freezer`, networking controllers, `perf_event`, `hugetlb`, `pids`, `rdma`, `misc`, `dmem`, and optional `debug`.
- The file intentionally depends on the includer defining `SUBSYS` before inclusion.

## Control Flow
There is no runtime control flow. Preprocessor inclusion expands each enabled subsystem into whatever form the includer defines.

## Dependencies
Configuration macros decide which entries are present. It is included by `cgroup-defs.h` and `cgroup.h` with different `SUBSYS` definitions.

## Integration Points
Drives `enum cgroup_subsys_id`, subsystem extern declarations, and static branch declarations. Controller registration and array indexing depend on this order.

## Risks
Ordering is ABI-like inside the kernel: changing it affects subsystem IDs and arrays. A missing or extra config guard changes `CGROUP_SUBSYS_COUNT`. Including the file without `SUBSYS` defined is invalid by design.

## Test/Build Signals
Build signals include undefined `SUBSYS` or missing controller symbols for enabled configs. Runtime signals include correct controller IDs, `/proc/cgroups` listing, static-key enablement, and controller mount behavior.
