# Research: sources/linux/include/linux/entry-virt.h

## Purpose
Provides common helpers for handling pending thread work before transferring execution from host kernel to virtual guest mode.

## Important APIs/Data Structures
When `CONFIG_VIRT_XFER_TO_GUEST_WORK` is enabled, `XFER_TO_GUEST_MODE_WORK` combines reschedule, signal, notify, resume, and architecture-specific thread flags. Hooks include `arch_xfer_to_guest_mode_handle_work()`, `xfer_to_guest_mode_handle_work()`, `xfer_to_guest_mode_prepare()`, `__xfer_to_guest_mode_work_pending()`, and `xfer_to_guest_mode_work_pending()`.

## Control Flow
Virtualization code checks pending TIF flags before guest entry. If work is pending, it handles generic and architecture-specific work. Immediately before guest transition with IRQs disabled, `xfer_to_guest_mode_prepare()` prepares tick/nohz state and `xfer_to_guest_mode_work_pending()` performs the final check.

## Dependencies
Includes static call types, resume-user-mode, syscalls, seccomp, sched, and tick headers.

## Integration Points
Integrates KVM/virtualization guest entry paths with scheduler, signals, resume notifications, and nohz user entry preparation.

## Risks
The final pending-work check must run with interrupts disabled to avoid entering a guest while host work is pending. Architecture-specific work bits must not conflict with generic flags.

## Test/Build Signals
Signals include virtualization builds with `CONFIG_VIRT_XFER_TO_GUEST_WORK`, guest-entry tests under pending signals/reschedule, lockdep IRQ assertions, and nohz/tick behavior during guest transitions.
