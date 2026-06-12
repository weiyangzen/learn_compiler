# Research: sources/linux/kernel/power/console.c

## Purpose
`console.c` manages virtual-terminal switching around suspend/resume. It lets drivers declare whether a VT switch is required and moves kernel messages to a suspend console when needed.

## Important APIs/Data Structures
- `SUSPEND_CONSOLE` is the last virtual console slot.
- `orig_fgconsole`, `orig_kmsg`, and `vt_switch_done` remember pre-suspend console state.
- `vt_switch_mutex` protects `pm_vt_switch_list`.
- `struct pm_vt_switch` tracks a device and whether it requires a VT switch.
- Public APIs: `pm_vt_switch_required()`, `pm_vt_switch_unregister()`, `pm_prepare_console()`, and `pm_restore_console()`.

## Control Flow
Drivers call `pm_vt_switch_required()` to add or update their requirement entry; unregister removes it. `pm_vt_switch()` returns true when no driver has registered, console suspend is disabled, or any registered driver requires switching. `pm_prepare_console()` moves to `SUSPEND_CONSOLE`, marks that the switch happened, and redirects kernel messages. `pm_restore_console()` moves back to the saved foreground console and restores kmsg redirection when a switch was performed or when current policy still requires one.

## Dependencies
- VT and console helpers: `vt_move_to_console()`, `vt_kmsg_redirect()`, and `console_suspend_enabled`.
- Device pointers identify per-driver requirements.
- Mutex/list/slab infrastructure stores the requirement list.
- `power.h` integrates these calls into system suspend/resume flows.

## Integration Points
- Console and graphics/display drivers use `pm_vt_switch_required()` to opt in or out of suspend VT switching.
- System suspend code calls prepare/restore around device suspend/resume.
- Kernel command-line console suspend policy affects whether switching is forced.

## Risks
- If a driver forgets to unregister, stale device pointers remain in the list.
- The default behavior preserves old VT-switch behavior when no driver has declared support.
- This source has a visibly over-indented closing brace after allocation failure in the shown subset; compilation/format review should verify the block structure.

## Test/Build Signals
- Build depends on `CONFIG_VT_CONSOLE_SLEEP`.
- Runtime tests should cover no registered drivers, one switchless driver, one requiring driver, `no_console_suspend`, allocation failure from registration, and restore after failed `vt_move_to_console()`.
- Observable signals are console switch to `MAX_NR_CONSOLES - 1`, kmsg redirection, and restoration of the original foreground console.
