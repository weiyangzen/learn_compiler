# Research: sources/linux/drivers/xen/time.c

## Purpose
This file implements Xen runstate-based stolen-time accounting for paravirtual time. It registers per-vCPU runstate memory with Xen and exposes steal-clock data to the scheduler accounting path.

## Important APIs and Data Structures
Per-CPU `struct vcpu_runstate_info xen_runstate` is updated by Xen. `old_runstate_time` preserves accumulated time across suspend/resume. Public functions include `xen_manage_runstate_time()`, `xen_vcpu_stolen()`, `xen_steal_clock()`, `xen_setup_runstate_info()`, and `xen_time_setup_guest()`.

## Control Flow
`xen_setup_runstate_info()` registers each CPU's runstate memory with `VCPUOP_register_runstate_memory_area`. Snapshot helpers read `state_entry_time` before and after copying the structure, retrying when the hypervisor update flag or timestamp changes. `xen_steal_clock()` returns runnable plus offline time. Suspend handling snapshots deltas before suspend, accumulates them after resume, and frees temporary storage. Guest time setup enables the runstate update flag assist and installs the Xen steal-clock static call.

## Dependencies
The file depends on Xen VCPU and vm_assist hypercalls, per-CPU storage, paravirt steal-clock static calls, scheduler cputime accounting, Xen event/runstate definitions, and static keys for paravirt steal accounting.

## Integration Points
The scheduler calls the steal-clock hook after `xen_time_setup_guest()`. CPU bringup code calls `xen_setup_runstate_info()`. Suspend/resume paths call `xen_manage_runstate_time()` so runstate counters remain monotonic across Xen suspend cycles.

## Risks
Runstate snapshots are shared-memory reads updated by Xen, so barriers and retry logic are required. On 32-bit systems, non-atomic 64-bit counter reads can tear without `get64()`. Suspend backup allocation can fail, causing accounting discontinuity. `xen_setup_runstate_info()` BUGs on hypercall failure.

## Test and Build Signals
Build requires Xen time/runstate and paravirt steal-clock support. Runtime signals include nonzero steal time under CPU contention, correct `xen_vcpu_stolen()` results for runnable vCPUs, successful runstate registration for each vCPU, and no stolen-time regression after suspend/resume.
