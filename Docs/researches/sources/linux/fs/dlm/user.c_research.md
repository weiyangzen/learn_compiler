# Research: sources/linux/fs/dlm/user.c

## Purpose
This file implements DLM userspace device interfaces: the global control device, per-lockspace devices, monitor device, userspace lock/unlock/purge commands, AST/BAST callback delivery, and compat ABI conversion.

## Important APIs/Data Structures
It defines compat request/result structures under `CONFIG_COMPAT`, per-device `file_operations`, and miscdevices `dlm-control` and `dlm-monitor`. Public functions include `dlm_user_add_ast()`, `dlm_device_deregister()`, `dlm_user_daemon_available()`, `dlm_user_init()`, and `dlm_user_exit()`. It uses `struct dlm_user_proc`, `struct dlm_user_args`, `struct dlm_write_request`, `struct dlm_lock_params`, `struct dlm_lock_result`, and callback objects from `memory.c`.

## Control Flow
Control-device writes create or remove lockspaces after version and capability checks. Per-lockspace writes dispatch lock, unlock, deadlock, or purge commands to lower lock APIs and allocate user argument blocks. AST producers call `dlm_user_add_ast()`, which filters orphan/dead/end-of-life locks, creates a callback object, copies optional LVB data, queues it on the process AST list, and wakes readers. Device reads either return the ABI version or block until one queued callback can be copied to userspace. Device open creates a per-process tracking object; close marks it closing, clears process locks, and drops lockspace references.

## Dependencies
It depends on miscdevice, file/poll/waitqueue APIs, Linux DLM UAPI headers, lockspace lookup/release, lock operation helpers, AST callback helpers, config state, memory allocation helpers, and DLM tracepoints.

## Integration Points
`main.c` registers the user subsystem. Userspace daemons use `dlm-control` to create/remove lockspaces and per-lockspace devices for lock operations. Lock code calls `dlm_user_add_ast()` to deliver completion/blocking callbacks. Monitor open/close is used to decide whether a modern userspace daemon is active and to stop lockspaces when the monitor closes.

## Risks
The ABI supports both native and compat layouts, so count checks, pointer conversion, and result sizing must remain exact. Callback delivery races with process close and orphan cleanup, protected by `ls_clear_proc_locks` and process locks. End-of-life handling removes locks from process ownership only after final AST delivery. Capability checks gate lockspace create/remove, but per-lockspace commands rely on device access permissions and lockspace lookup.

## Test/Build Signals
Build signals include UAPI structure compatibility and miscdevice registration. Runtime signals include version reads from devices, successful lockspace minor allocation, lock/unlock commands returning lock IDs or errors, AST/BAST reads with optional LVB payloads, compat users receiving 32-bit result structures, monitor open state affecting `dlm_user_daemon_available()`, and close paths freeing process locks without later AST use-after-free.
