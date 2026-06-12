# Research: sources/linux/arch/powerpc/platforms/pseries/mobility.c

## Purpose
Implements pSeries partition mobility support, including migration-triggered device-tree updates, suspend/join orchestration across CPUs, VASI session monitoring, migration cancellation, and the sysfs/syscall interfaces used to initiate migration.

## Important APIs/data structures
- Device-tree update helpers: `mobility_rtas_call()`, `delete_dt_node()`, `update_dt_property()`, `update_dt_node()`, `add_dt_node()`, `pseries_devicetree_update()`.
- Migration fixup and session helpers: `post_mobility_fixup()`, `poll_vasi_state()`, `wait_for_vasi_session_suspending()`, `wait_for_vasi_session_completed()`.
- Suspend orchestration: `do_suspend()`, `struct pseries_suspend_info`, `do_join()`, `pseries_suspend()`.
- Top-level migration entry: `pseries_migrate_partition()`.
- User interfaces: `rtas_syscall_dispatch_ibm_suspend_me()`, sysfs `migration` attribute, `api_version`.

## Control flow
- Migration can be initiated either by the RTAS syscall dispatch entry or by writing a stream ID to `/sys/kernel/mobility/migration`.
- `pseries_migrate_partition()` first suspends VAS and HVPIPE services, waits for the VASI session to reach `H_VASI_SUSPENDING`, optionally relaxes the hard-lockup watchdog, then calls `pseries_suspend()`.
- `pseries_suspend()` retries `stop_machine(do_join, ...)` up to five times with exponential backoff if the partition still appears to be in the suspending state.
- `do_join()` disables interrupts and issues `H_JOIN` on each CPU:
  - one CPU gets `H_CONTINUE` and performs `do_suspend()`/`ibm,suspend-me`;
  - resumed CPUs returning from `H_JOIN` coordinate wakeup through `pseries_suspend_info`, then prod other CPUs with `H_PROD`.
- On successful resume, `post_mobility_fixup()` reactivates firmware, tears down and rebuilds cacheinfo references, updates the device tree through `ibm,update-nodes` and `ibm,update-properties`, then reapplies security mitigations and 24x7 system info.
- On failure, `pseries_cancel_migration()` sends `H_VASI_SIGNAL_CANCEL`.
- DT updates interpret firmware action streams for delete/update/add and either detach nodes, patch properties incrementally, or configure/attach DLPAR nodes.

## Dependencies
- RTAS services for update-nodes, update-properties, and suspend-me.
- Hypervisor calls `H_VASI_STATE`, `H_VASI_SIGNAL`, `H_JOIN`, and `H_PROD`.
- DLPAR helpers for node attach/detach/configure and cacheinfo rebuild helpers.
- VAS and HVPIPE migration hooks.
- Optional watchdog sysctl support under `CONFIG_PPC_WATCHDOG` and `CONFIG_SYSCTL`.

## Integration points
- Exposes the migration ABI used by userspace tools like `drmgr`.
- Coordinates with `papr-hvpipe.c` and VAS code so those services quiesce across migration.
- Updates the live OF tree and therefore affects all device drivers consuming OF-backed topology after resume.

## Risks
- This is a stop-machine, firmware-coordinated suspend path; failure handling is necessarily narrow and mistakes can strand the partition mid-migration.
- Device-tree update parsing is incremental and buffer-format-sensitive; malformed or partial firmware data can corrupt live OF state.
- The platform-facilities subtree is intentionally ignored on add/remove because drivers cannot handle it, which is pragmatic but leaves a known asymmetry.
- Concurrency with CPU hotplug and cacheinfo consumers is managed explicitly; incorrect locking would destabilize post-resume topology handling.

## Test/build signals
- Sysfs node creation under `/sys/kernel/mobility/` is the main runtime visibility.
- Logs around VASI state transitions, suspend retries, and post-migration DT updates provide operational evidence.
- Behavior depends on optional watchdog/sysctl configs and on firmware supporting the mobility RTAS/hcall set.
