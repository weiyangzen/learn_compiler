# Research: sources/linux/include/linux/usb/otg-fsm.h

## Purpose
Defines the USB OTG finite-state-machine model, timers, inputs, outputs, operation callbacks, and helper wrappers.

## Important APIs/Data Structures
`enum otg_fsm_timer` names standard and auxiliary OTG timers. `struct otg_fsm` stores OTG input signals, application requests, FSM outputs, current protocol/state, timer flags, locks, and pointers to OTG/ops data. `struct otg_fsm_ops` supplies hardware operations for VBUS charge/drive, local connect/SOF, data pulse, ADP probe/sense, timers, and starting host/gadget roles. Inline helpers call ops when present and return `-EOPNOTSUPP` for missing mandatory behavior. `otg_statemachine` advances the FSM.

## Control Flow
Hardware/PHY/role code updates `otg_fsm` input bits and invokes `otg_statemachine`. The FSM evaluates OTG state transitions, starts or stops timers, drives VBUS or local connection outputs, and starts host or gadget controllers through callbacks.

## Dependencies
Depends on mutex and errno facilities plus USB OTG state definitions from related USB headers in consumers.

## Integration Points
Integrates OTG transceiver signals, HNP/SRP/ADP behavior, host-controller start/stop, gadget-controller start/stop, and timer scheduling.

## Risks
The FSM is stateful and timing-sensitive; stale input bits or missed timers can wedge role transitions. Optional ops must be checked because helpers can return unsupported. VBUS drive and charge operations have electrical side effects.

## Test/Build Signals
Signals include OTG state-transition tests, A/B-device role changes, SRP/HNP timing, timer add/delete coverage, host/gadget start callbacks, and VBUS/session-valid event handling.
