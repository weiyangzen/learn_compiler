# Research: sources/linux/drivers/xen/manage.c

## Purpose
This file handles Xen toolstack requests for guest shutdown, reboot, suspend, and sysrq by watching Xenstore control nodes and coordinating Linux suspend/resume plumbing.

## Important APIs and Data Structures
`enum shutdown_state` tracks whether a transition is already in progress. `struct shutdown_handler` maps Xenstore command strings to callbacks. `xen_resume_notifier_register()` exports a raw notifier chain for resume listeners. Xenstore watches monitor `control/shutdown` and, when enabled, `control/sysrq`.

## Control Flow
`xen_setup_shutdown_event()` registers a Xenstore notifier and reboot notifier. Once Xenstore is available, `setup_shutdown_watcher()` installs watches and advertises supported features. The shutdown watch reads and acknowledges `control/shutdown`, dispatching to poweroff, reboot, or suspend. Suspend freezes tasks, suspends devices and xenstore, runs `HYPERVISOR_suspend()` under `stop_machine()`, restores grant tables, IRQs, timers, console, xenstore, and devices, then thaws tasks.

## Dependencies
The file depends on Xenbus/Xenstore watches, Linux reboot, freezer, PM device suspend/resume, syscore ops, stop_machine, hibernate callbacks, grant-table suspend/resume, event IRQ resume, Xen timer/console hooks, and architecture-specific Xen suspend hooks.

## Integration Points
`grant-table.c` supplies `gnttab_suspend()`/`gnttab_resume()`. `events_base.c` supplies `xen_irq_resume()`. Xenbus receives suspend/resume/cancel notifications. External Xen toolstack commands enter through Xenstore.

## Risks
Only one shutdown request is processed at a time; ignored or malformed commands reset state after logging. Suspend failure paths must unwind freezer, device PM, xenstore, and transition mutex state in the right order. Resume behavior differs depending on whether Xen cancelled the suspend. Sysrq handling is optional and must tolerate Xenstore watch firings with missing or empty values.

## Test and Build Signals
Build signals include optional `CONFIG_HIBERNATE_CALLBACKS` and `CONFIG_MAGIC_SYSRQ` paths. Runtime signals include Xenstore feature nodes being written, poweroff/reboot commands invoking orderly transitions, suspend/resume restoring events/grants/timers, sysrq requests being acknowledged and handled, and no stuck `shutting_down` state after failed commands.
