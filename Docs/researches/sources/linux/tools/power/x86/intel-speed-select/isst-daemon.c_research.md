# Research: sources/linux/tools/power/x86/intel-speed-select/isst-daemon.c

## Purpose

`isst-daemon.c` provides daemon and polling support for reacting to out-of-band Intel Speed Select perf-profile level changes. It detects current-level changes per package/die/punit, then online/offline CPUs or applies cgroup v2 isolation so Linux follows the active core mask for the new level.

## Important APIs and Data Structures

- `per_package_levels_info[MAX_PACKAGE_COUNT][MAX_DIE_PER_PACKAGE][MAX_PUNIT_PER_DIE]` caches the last observed level for each power domain.
- `per_package_levels_tm` throttles checks to avoid processing the same domain more than once every two seconds.
- `process_level_change()` is the public update routine used by polling and likely HFI event code.
- `isst_daemon()` starts daemon mode, HFI mode, or polling mode depending on arguments.
- `daemonize()` forks, creates a session, closes descriptors, changes to `/tmp`, and writes `/tmp/hfi-events.pid`.

## Control Flow

`isst_daemon()` installs signal handling, initializes cached levels, and chooses between HFI initialization and polling. If OOB mode is requested without debug, poll interval, or no-daemon mode, it daemonizes first.

Polling calls `poll_for_config_change()`, which iterates online power domains through `for_each_online_power_domain_in_set()` and invokes `process_level_change()`. That routine validates the `struct isst_id`, enforces a two-second throttle, reads current cTDP level, ignores locked domains, compares the cached level, fetches the current level's core mask, and then either isolates CPUs through cgroup v2 or directly writes CPU online state through `set_cpu_online_offline()`.

Signals `SIGINT` and `SIGTERM` call `hfi_exit()` and terminate the process.

## Dependencies

The daemon depends on `isst.h` shared APIs, cTDP level/coremask operations, topology iteration, CPU online/offline helpers, cgroup v2 helpers, and external HFI functions `hfi_main()` and `hfi_exit()` declared in the header. It also uses POSIX daemonization APIs, `/tmp/hfi-events.pid`, and system CPU/cgroup kernel interfaces via helpers in `isst-config.c`.

## Integration Points

The CLI enters this file through `isst_daemon()` when `--oob` is selected. `process_level_change()` is also exposed in `isst.h`, making it reusable by event-driven HFI code. The file relies on the platform backend already being selected and CPU maps already created by `isst-config.c`.

## Risks

- Signal handling calls `exit()` directly after `hfi_exit()`, so normal cleanup in the caller is bypassed.
- Daemonization closes descriptors, which can hide later error messages unless output is redirected elsewhere.
- The level cache indexes directly by package/die/punit and assumes IDs are within configured maximums.
- CPU hotplug/isolation changes are disruptive and can affect unrelated workloads.
- The code falls back from cgroup v2 isolation to CPU online/offline when cgroup setup fails.
- HFI mode with no poll interval prints "Must specify poll-interval" after trying `hfi_main()`, which is a potentially confusing control path.

## Test and Build Signals

Build signals include unresolved HFI symbols and helper prototypes. Runtime validation requires root, working Speed Select backend state, and writable CPU/cgroup interfaces. Useful tests are debug/no-daemon polling with a short interval, forced level-change simulation through backend state, cgroup v2 enabled and disabled paths, pid-file lock behavior, and SIGINT cleanup.
