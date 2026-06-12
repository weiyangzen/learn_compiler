# Research: sources/linux/kernel/entry/virt.c

## Purpose
`virt.c` handles pending thread work before transferring execution to a guest virtual CPU. It provides a generic helper for virtualization code that needs user-mode-like work handling before entering guest mode.

## Important APIs/Data Structures
- `xfer_to_guest_mode_handle_work()` is the exported GPL entry point.
- `xfer_to_guest_mode_work()` drains `XFER_TO_GUEST_MODE_WORK` thread flags.
- Thread flags handled include signal/notify-signal, need-resched, lazy need-resched, notify-resume, and architecture-specific guest transfer work.

## Control Flow
The public helper reads current thread flags with interrupts and preemption enabled. If no guest-transfer work is pending, it returns success. Otherwise it loops: pending signals return `-EINTR`, reschedule flags call `schedule()`, notify-resume work calls `resume_user_mode_work(NULL)`, and architecture-specific work is delegated to `arch_xfer_to_guest_mode_handle_work()`. The loop rereads flags until no `XFER_TO_GUEST_MODE_WORK` remains.

## Dependencies
- `linux/entry-virt.h` for guest-transfer work declarations and architecture hooks.
- Scheduler and resume-user-mode work helpers through the included entry-virt interface.
- Thread flag definitions used by virtualization entry paths.

## Integration Points
- Exported for KVM or other virtualization code that enters guest mode from an outer loop.
- Complements lower-level guest-entry checks that may run with interrupts disabled immediately before VM entry.
- Gives architectures a hook to handle their own guest-transfer work conditions.

## Risks
- Callers expect interrupts and preemption to be enabled; using it from the wrong context can break scheduling assumptions.
- Signal work aborts guest entry with `-EINTR`, so callers must propagate or handle that condition correctly.
- Architecture hook return codes directly stop guest entry and must be interpreted by the caller.

## Test/Build Signals
- Built when `CONFIG_VIRT_XFER_TO_GUEST_WORK` selects `virt.o`.
- Runtime coverage should include no-work fast path, pending reschedule, pending signal abort, notify-resume, and architecture hook error returns.
- Export presence can be checked by virtualization modules that link against `xfer_to_guest_mode_handle_work()`.
