# Research: sources/linux/drivers/misc/vmw_balloon.c

## Purpose
`vmw_balloon.c` implements the VMware memory balloon driver. It negotiates capabilities with the VMware hypervisor, inflates by reserving guest pages and locking them in the monitor, deflates by unlocking/freeing pages, optionally reacts to VMCI doorbells, and can provide a shrinker for memory-pressure deflation.

## Important APIs/Data Structures
The central object is the global `struct vmballoon`, containing target/current size, capabilities, batching state, balloon lists, huge-page list, VMCI doorbell handle, delayed work, locks, shrinker, and optional stats. `struct vmballoon_ctl` carries page lists for inflate/deflate operations. `struct vmballoon_batch_entry` is the hypervisor batch command format. Major helpers include `vmballoon_send_start()`, `vmballoon_send_get_target()`, `vmballoon_lock()`, `vmballoon_inflate()`, `vmballoon_deflate()`, `vmballoon_reset()`, `vmballoon_work()`, and optional `vmballoon_migratepage()`.

## Control Flow
Late init exits unless running on the VMware hypervisor, initializes delayed work, optional shrinker, balloon migration info, locks/lists, marks reset required, queues immediate work, and creates debugfs. The worker resets protocol when needed, asks the host for target size, computes change, and inflates or deflates. Inflate allocates 2M pages when supported, falls back to 4K pages on allocation/refusal, notifies the host through batched or legacy backdoor commands, and enqueues successful pages. Deflate dequeues ballooned pages, optionally coordinates unlock with the host, updates counters, frees pages, and returns refused pages to balloon lists. Reset cleans VMCI, pops all pages without unlock, renegotiates capabilities, configures batching, sets doorbell, sends guest id, and clears reset state.

## Dependencies
The driver depends on x86 VMware hypervisor detection, VMware backdoor I/O port commands, Linux balloon compaction APIs, page allocation/freeing, static keys, workqueues, rwsems/spinlocks, optional debugfs, optional balloon migration, optional VMCI doorbell APIs, and optional shrinker registration.

## Integration Points
The module aliases VMware DMI and `vmware_vmmemctl`. VMCI integration uses a doorbell to schedule immediate balloon work when the host changes target size. The balloon subsystem tracks 4K balloon pages and migration; this driver separately tracks 2M pages. Debugfs file `vmmemctl` exposes live stats after first read. The optional shrinker can deflate pages under memory pressure when `vmwballoon_shrinker_enable` is set.

## Risks
Backdoor communication uses inline assembly and strict command/capability negotiation. Reset can race with normal operations, so `conf_sem`, `comm_lock`, and `reset_required` handling are critical. 2M page refusal splitting is complex and can affect accounting. The shrinker may degrade performance and is disabled by default. VMCI cleanup and delayed work ordering on exit must prevent callbacks after teardown. Some state, such as target reads, intentionally tolerates staleness.

## Test/Build Signals
Build requires VMware balloon dependencies and architecture support for the backdoor path; VMCI, debugfs, shrinker, and migration paths depend on their configs. Runtime signals include `-ENODEV` outside VMware, successful start/guest-id commands, target polling every second, correct inflate/deflate accounting, batch/legacy fallback behavior, VMCI doorbell scheduling, debugfs stats consistency, shrinker deflation when enabled, migration behavior under compaction, and full page release on module exit.
