# Research: sources/linux/include/xen/arm/hypercall.h

## Purpose
This header declares the ARM Linux Xen hypercall interface and provides small wrappers for platform and suspend operations.

## Important APIs/Data Structures
It declares `privcmd_call` and typed hypercall entry points such as `HYPERVISOR_xen_version`, `HYPERVISOR_console_io`, `HYPERVISOR_grant_table_op`, `HYPERVISOR_sched_op`, `HYPERVISOR_event_channel_op`, `HYPERVISOR_hvm_op`, `HYPERVISOR_memory_op`, `HYPERVISOR_physdev_op`, `HYPERVISOR_vcpu_op`, `HYPERVISOR_vm_assist`, `HYPERVISOR_dm_op`, `HYPERVISOR_platform_op_raw`, and `HYPERVISOR_multicall`. `HYPERVISOR_platform_op` fills `XENPF_INTERFACE_VERSION`; `HYPERVISOR_suspend` builds a `sched_shutdown` with `SHUTDOWN_suspend`.

## Control Flow
Subsystems build Xen interface operation structures and call the matching hypercall wrapper. The platform wrapper mutates the operation with the current interface version before entering Xen. Suspend ignores the ARM `start_info_mfn` argument and requests scheduler shutdown/suspend through `SCHEDOP_shutdown`.

## Dependencies
The header includes `<linux/bug.h>` and Xen public headers for Xen, sched, and platform operation structures. It references `domid_t`, `struct xen_platform_op`, `struct multicall_entry`, and `struct xen_dm_op_buf`.

## Integration Points
It is the ARM bridge used by Xen events, grant tables, hvm parameter access, console I/O, memory management, vCPU operations, and privileged dom0 operations.

## Risks
Hypercall argument structures are ABI-sensitive; wrong versions or pointer lifetimes can fail in the hypervisor. `HYPERVISOR_suspend` deliberately ignores `start_info_mfn` on ARM, so shared x86 assumptions should not be copied here. Return values are hypervisor status codes and must be checked by callers.

## Test/Build Signals
Build signals include successful ARM Xen compilation against the public interface headers. Runtime signals include successful xen version queries, event-channel operations, grant-table calls, platform ops with accepted interface version, and suspend requests reaching Xen.
