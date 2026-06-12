# Research: sources/linux/drivers/pci/hotplug/pciehp_ctrl.c

## Purpose

This file implements the PCIeHP slot state machine. It handles button presses, presence/link changes, user enable/disable requests, power sequencing, indicator updates, device configuration, and safe versus surprise removal semantics.

## Important APIs/Data Structures

- `pciehp_request()` records pending hardware or synthetic events and wakes the IRQ thread when not in polling mode.
- `pciehp_handle_button_press()` manages the five-second attention-button delay and cancellation behavior.
- `pciehp_handle_disable_request()` services user or delayed button disable requests.
- `pciehp_handle_presence_or_link_change()` handles card insertion, removal, and link-up/down events and drives state transitions.
- Internal helpers `board_added()`, `remove_board()`, `pciehp_enable_slot()`, and `pciehp_disable_slot()` perform the actual power and enumeration work.
- Sysfs entry points `pciehp_sysfs_enable_slot()` and `pciehp_sysfs_disable_slot()` enqueue requests and wait for completion through `controller->requester`.

## Control Flow

- Enabling a slot runtime-resumes the port, checks MRL latch and power status, powers on if supported, blinks the power indicator, waits for link training, checks power fault state, configures subordinate devices, and sets final indicators.
- Disabling a slot runtime-resumes the port, verifies it is powered, unconfigures subordinate devices, optionally powers off, masks link/presence events caused by power-off, turns off the power indicator, and resets link-bandwidth-management state.
- Attention button press in `ON_STATE` or `OFF_STATE` moves to a blinking state, changes indicators, and schedules delayed work. A second press cancels the pending operation and restores the prior stable state.
- Presence or link change while on causes surprise removal first because the device identity can no longer be trusted. If the slot is occupied or link is active afterward, the state machine powers on and configures the slot.
- Sysfs requests are accepted only in compatible states; they queue either a presence-detect event or `DISABLE_SLOT` and then wait until pending events are drained and the IRQ thread is idle.

## Dependencies

- Uses shared controller state, constants, and helpers from `pciehp.h`.
- Calls hardware helpers for power, indicators, latch, presence, link, and power fault handling.
- Calls PCI enumeration helpers `pciehp_configure_device()` and `pciehp_unconfigure_device()`.
- Uses runtime PM, mutexes, delayed work, atomic pending-event operations, wait queues, and PCI hotplug tracepoints.
- Includes internal PCI helpers for link-bandwidth-management reset.

## Integration Points

- IRQ or polling code feeds this file through `pciehp_request()` and the `pciehp_handle_*()` functions.
- Generic sysfs `power` writes enter through the exported sysfs enable/disable callbacks.
- `pciehp_core.c` calls presence checks that synthesize events consumed by this state machine.
- Device enumeration/removal happens through PCIeHP PCI helper code declared in `pciehp.h`.
- Tracepoints `trace_pci_hp_event()` expose card/link changes to tracing infrastructure.

## Risks

- State transitions rely on `state_lock`; missing the lock around reads or writes can race with button work, sysfs requests, and IRQ-thread events.
- Surprise removal intentionally tears down devices even if another card is immediately present, because identity cannot be trusted. Changing that behavior risks stale driver access to replacement hardware.
- Power sequencing includes required one-second waits after power-off; removing them can violate PCIe hotplug timing requirements.
- Sysfs callers wait for pending events and IRQ-thread idleness. If event handling fails to wake `requester`, user writes can block.
- Presence and link reads can fail; the control flow treats nonpositive values as absent/inactive in some paths, so error propagation must be considered carefully.

## Test/Build Signals

- Build signal: this file must link with hardware access and PCI enumeration helpers declared in `pciehp.h`.
- Hot-add signal: insertion or sysfs enable should reach `board_added()`, configure subordinate devices, set power indicator on, and transition to `ON_STATE`.
- Hot-remove signal: removal or sysfs disable should call `pciehp_unconfigure_device()`, power off when supported, and transition to `OFF_STATE`.
- Button signal: a first press should blink for five seconds and a second press during blinking should cancel.
- Trace signal: card present/not present and link up/down events should emit PCI hotplug trace events.
