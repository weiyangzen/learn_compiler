# Research: sources/linux/tools/power/x86/intel-speed-select/isst-config.c

## Purpose

`isst-config.c` is the main command-line frontend for the Intel Speed Select tool. It parses global options and feature commands, discovers CPU/package/die/punit topology, selects the platform backend through `/dev/isst_interface`, and coordinates read/write operations for perf-profile, base-freq, turbo-freq, core-power, turbo-mode, OOB daemon mode, CPU hotplug, and cgroup v2 CPU isolation.

## Important APIs and Data Structures

- `struct process_cmd_struct` maps `FEATURE COMMAND` pairs to handler functions and integer arguments.
- Global command state includes `tdp_level`, `fact_bucket`, `fact_avx`, `fact_trl`, output format flags, CLOS fields, target CPU arrays, and topology limits.
- `struct _cpu_map` stores per-logical-CPU `core_id`, `pkg_id`, `die_id`, `punit_id`, punit-local CPU/core IDs, and initialization state.
- `set_isst_id()` converts a logical CPU into the shared `struct isst_id` used by all Speed Select operations.
- `for_each_online_power_domain_in_set()` and `for_each_online_target_cpu_in_set()` are the main iteration APIs used by command handlers.
- `alloc_cpu_set()`, `free_cpu_set()`, `set_cpu_mask_from_punit_coremask()`, `get_cpu_count()`, and `get_max_punit_core_id()` manage CPU masks and punit-domain mapping.
- `parse_cpu_command()` accepts comma/range syntax such as `1,2,4..6,8-10`.
- `process_command()` dispatches parsed feature commands to either `isst_cmds` or `clx_n_cmds`.

## Control Flow

Startup enters `main()`, sets `outf` to `stderr`, then calls `cmdline()`. `cmdline()` checks privilege, detects CPU model through CPUID and `/proc/cpuinfo`, validates `/dev/isst_interface` for non-CLX-N systems, fills `isst_platform_info`, installs backend ops, parses global options, initializes mailbox delay/retry parameters, computes topology size, optionally forces CPUs online, caches topology to `/var/run/isst_cpu_topology.dat`, and creates the CPU map.

Normal command flow passes control to `process_command()`, which matches feature and command strings, parses command-specific options, and invokes the handler. Read commands generally call a backend wrapper such as `isst_get_process_ctdp()` or `isst_get_pbf_info()` and then display through `isst-display.c`. Write commands call `check_privilege()`, perform backend operations, and emit common success/failure records.

Special flows include:

- `dump_isst_config()` dumps all or selected TDP levels for each selected power domain.
- `set_tdp_level_for_cpu()` changes perf-profile level and can adjust uncore frequency plus online/offline or cgroup isolation state.
- `set_pbf_for_cpu()` enables/disables base-freq and optionally configures core-power priorities in auto mode.
- `set_fact_for_cpu()` enables/disables turbo-freq, manages core-power state, and sets/restores TRL MSR values.
- CLOS/core-power handlers enable QoS, configure CLOS records, and associate CPUs with CLOS IDs.
- OOB mode calls `isst_daemon()` after topology setup.

## Dependencies

This file depends on `isst.h` for shared structures, backend wrapper prototypes, display functions, and constants. It directly uses `/dev/isst_interface`, sysfs CPU topology and cpufreq files, `/sys/fs/cgroup`, `/proc/cpuinfo`, CPUID, Linux ioctl definitions from `<linux/isst_if.h>`, CPU affinity macros, and standard POSIX file APIs.

## Integration Points

`isst-config.c` is the integration hub for the Speed Select files in this work item. It provides common helpers consumed by `isst-core.c`, `isst-core-mbox.c`, `isst-core-tpmi.c`, `isst-daemon.c`, and `isst-display.c`, including debug/output accessors, topology lookup, CPU mask conversion, platform detection, and cgroup utilities. It chooses mailbox or TPMI platform ops through `isst_fill_platform_info()` and `isst_set_platform_ops()`.

## Risks

- Many operations require root or writable kernel interfaces; read-only mode is enforced only for some write paths through `check_privilege()`.
- The topology cache under `/var/run/isst_cpu_topology.dat` can become stale if topology changes outside the tool.
- CPU online/offline and cgroup v2 isolation change system scheduling behavior and can disrupt workloads.
- Several fixed-size buffers format sysfs paths, CPU lists, and command output; truncation is possible on very large systems.
- Global command state means handlers are not reentrant.
- `parse_cpu_command()` allows up to `MAX_CPUS_IN_ONE_REQ`; excess CPUs cause fatal command failure.
- CLX-N has special emulation behavior based on cpufreq base frequencies rather than hardware feature toggles.

## Test and Build Signals

Build signals are compile-time C warnings for the command parser and sysfs/ioctl call sites. Runtime validation requires supported Intel hardware, `/dev/isst_interface`, matching kernel interface version, cpufreq/sysfs availability for relevant features, and root permissions for writes. Useful smoke checks include `--version`, `--info`, `perf-profile info`, JSON output with `-f json`, targeted `--cpu` parsing, and read-only behavior as a non-root user.
