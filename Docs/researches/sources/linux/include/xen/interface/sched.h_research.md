# Research: sources/linux/include/xen/interface/sched.h

## Purpose
`sched.h` defines guest scheduler hypercall operations for yielding, blocking, shutdown, event-channel polling, remote shutdown, watchdogs, and temporary CPU pin overrides.

## Important APIs/data structures
- `SCHEDOP_yield`, `block`, `shutdown`, `poll`, `remote_shutdown`, `shutdown_code`, `watchdog`, and `pin_override`.
- `struct sched_shutdown`, `sched_poll`, `sched_remote_shutdown`, `sched_watchdog`, and `sched_pin_override`.
- Shutdown reasons include `SHUTDOWN_poweroff`, `reboot`, `suspend`, `crash`, `watchdog`, and `soft_reset`.

## Control flow
A guest calls `HYPERVISOR_sched_op(cmd, arg)`. Blocking atomically unmasks event upcalls when required and sleeps until an event arrives. Polling waits for any listed event-channel port or timeout. Shutdown reports a reason to Xen/control tools; suspend has special resume/cancel return semantics. Watchdog setup, poke, and destroy are encoded by `id` and `timeout`.

## Dependencies
The header includes `xen/interface/event_channel.h` for `evtchn_port_t` and depends on Xen domain control semantics for shutdown handling.

## Integration points
Linux Xen idle, suspend/resume, panic/reboot, event polling, and watchdog paths consume this ABI. Toolstacks interpret shutdown reason codes to decide whether to destroy, restart, save, or report a guest.

## Risks
Suspend is architecture-sensitive; x86 PV guests must provide the start-info MFN in the extra hypercall argument. Incorrect event masking around `SCHEDOP_block` can cause wakeup races. Shutdown reasons are externally visible policy inputs.

## Test/build signals
Build coverage comes from Xen scheduler and lifecycle code. Runtime signals include VCPU idle wakeups, successful suspend/resume, expected reboot/poweroff behavior, and watchdog-triggered shutdown when configured.
