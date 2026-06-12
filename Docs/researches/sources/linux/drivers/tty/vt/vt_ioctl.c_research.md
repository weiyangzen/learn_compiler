# Research: sources/linux/drivers/tty/vt/vt_ioctl.c

## Purpose
`vt_ioctl.c` implements Linux virtual terminal and keyboard-display ioctl handling, VT switch coordination, console allocation/deallocation helpers, VT event waiting, secure attention key reset, compatibility ioctl translation, and suspend/resume console switching support.

## Important APIs/Data Structures
- Public entry points: `vt_ioctl()`, `vt_compat_ioctl()`, `vt_waitactive()`, `vt_event_post()`, `change_console()`, `reset_vc()`, `vc_SAK()`, `vt_move_to_console()`, and exported `pm_set_vt_switch()`.
- Internal helpers: `vt_k_ioctl()` handles KD and keyboard ioctls, `vt_io_ioctl()` handles console maps/unimaps/color maps, `vt_reldisp()` completes process-controlled VT switching, and `complete_change_console()` performs the actual switch.
- `struct vt_event_wait` combines a wait-list node, `struct vt_event`, and completion flag. `vt_events`, `vt_event_lock`, and `vt_event_waitqueue` implement user-visible `VT_WAITEVENT` and legacy active-console waits.
- Global state includes `vt_dont_switch`, `disable_vt_switch`, `fg_console`, `last_console`, `vc_cons[]`, and per-console `struct vc_data` fields such as `vt_mode`, `vt_pid`, `vt_newvt`, `vc_mode`, geometry, and palette state.

## Control Flow
- `vt_ioctl()` computes permission from controlling tty ownership or `CAP_SYS_TTY_CONFIG`, delegates first to KD/keyboard handling and console-map handling, then dispatches VT-specific commands.
- Mode-setting paths validate user input, copy small structs from user memory, often take `console_lock`, update `struct vc_data`, and return data through `put_user()` or `copy_to_user()`.
- VT activation allocates the destination console if needed and calls `set_console()`. If the current VT is under `VT_PROCESS`, `change_console()` records the pending target, signals the controlling process, and waits for `VT_RELDISP`; otherwise it calls `complete_change_console()`.
- Event waits queue a stack-local `vt_event_wait`, sleep interruptibly, then dequeue. Event posts update matching waiters under spinlock and wake the waitqueue.
- Resize and deallocation iterate `vc_cons[]` under console locking, skipping busy consoles and dropping tty-port references after deallocation.
- Compat handling converts pointer-bearing structures for `KDFONTOP` and unimap ioctls, while integer-only commands are forwarded unchanged.

## Dependencies
This file depends on tty core, console/vt internals, keyboard translation helpers, console font and unimap APIs, user-copy helpers, process/signal APIs, capability checks, PM suspend hooks, and x86 `ioperm` syscalls when `CONFIG_X86` is enabled.

## Integration Points
It is the ioctl front end used by VT tty devices and integrates with keyboard state (`vt_do_*` helpers), console rendering (`switch_screen`, blank/unblank, resize), selection tracking, SAK handling, suspend console migration, and userspace programs such as terminal managers and display servers that use `VT_PROCESS`.

## Risks
The main risks are races around console lifetime and foreground switching, user-copy ABI compatibility, preserving long-standing ioctl semantics, and correctly handling process-controlled switches when the controlling process exits. Permission checks must stay conservative because many commands alter global console state, keyboard maps, I/O permissions, or signal targets.

## Test/Build Signals
This file builds as part of the Linux VT/tty subsystem. Useful signals are kernel builds with VT and compat enabled, ioctl smoke tests for KD and VT commands, process-controlled VT switching tests with `VT_SETMODE`/`VT_RELDISP`, suspend/resume tests using `pm_set_vt_switch()`, and fault checks for `copy_from_user()`/`copy_to_user()` error returns.
