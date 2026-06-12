# Research: sources/linux/drivers/usb/common/usb-otg-fsm.c

## Purpose
This file implements the USB 2.0 OTG finite-state machine for dual-role devices that follow the OTG supplement. It drives host/peripheral protocol changes, SRP/HNP timers, VBUS control, and OTG state transitions.

## Important APIs and Data Structures
The exported API is `otg_statemachine(struct otg_fsm *fsm)`. Internal helpers include `otg_set_protocol()`, `otg_leave_state()`, `otg_hnp_polling_work()`, `otg_start_hnp_polling()`, and `otg_set_state()`. State is carried in `struct otg_fsm`, including inputs, timers, protocol, OTG state, ops callbacks, and delayed work.

## Control Flow
`otg_statemachine()` evaluates the current OTG state and signal bits, then calls `otg_set_state()` when a transition is required. Entering or leaving states starts and stops timers, toggles VBUS through ops, starts host or gadget protocol, requests SRP, enables HNP polling, and clears latch bits. The state table covers A-device states such as idle, wait-vrise, wait-bcon, host, suspend, peripheral, wait-vfall, and VBUS error, plus B-device states such as idle, SRP init, peripheral, wait-acon, and host.

## Dependencies
The file depends on `<linux/usb/otg-fsm.h>`, OTG state enums, delayed work, timers represented in the FSM object, and controller-specific `otg_fsm_ops` callbacks for VBUS, host, peripheral, data-pulse, and protocol control.

## Integration Points
Dual-role controller drivers instantiate `struct otg_fsm`, feed it ID/VBUS/session/HNP/SRP events, provide ops, and call `otg_statemachine()` from interrupt, workqueue, or timer contexts. The common Kconfig builds it as `usb-otg-fsm` when USB OTG support is selected.

## Risks
Correctness depends on controller drivers updating FSM inputs before each run and scheduling timers according to the OTG spec. State transitions perform side effects, so repeated or missed calls can leave host/gadget roles active incorrectly. HNP polling uses delayed work and must be cancelled when states change. Unsupported ops return errors that can prevent protocol transitions.

## Test and Build Signals
Build signals require `CONFIG_USB_OTG_FSM`, USB, OTG, and USB PHY support. Runtime signals include expected state names in debug logs, VBUS toggling, SRP/HNP success and timeout behavior, host/peripheral role handoff, and no delayed HNP work remaining after leaving HNP-capable states.
