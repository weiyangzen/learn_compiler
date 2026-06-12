# Research: sources/linux/drivers/usb/chipidea/otg_fsm.c

## Purpose
`otg_fsm.c` implements the ChipIdea OTG finite state machine integration for HNP and SRP. It provides sysfs inputs, hrtimer-backed OTG timers, FSM operation callbacks, IRQ event translation, and initialization/removal for Linux's generic OTG FSM.

## Important APIs/Data Structures
Public functions are `ci_hdrc_otg_fsm_init`, `ci_otg_fsm_work`, `ci_otg_fsm_irq`, `ci_hdrc_otg_fsm_start`, and `ci_hdrc_otg_fsm_remove`. Data structures used are `struct otg_fsm`, `struct usb_otg`, `struct ci_hdrc`, hrtimer state arrays in `ci_hdrc`, and the static `struct otg_fsm_ops ci_otg_ops`. Sysfs input attributes are `a_bus_req`, `a_bus_drop`, `b_bus_req`, and `a_clr_err`.

## Control Flow
Initialization wires PHY/gadget into `ci->otg`, initializes FSM fields, host request storage, timers, sysfs group, and OTGSC interrupts. Timers are stored in a bitmask with absolute expiry times; the hrtimer handler marks FSM timeout flags, schedules the next timer, and queues OTG work when transitions are needed. `ci_otg_fsm_work` runs `otg_statemachine` under runtime PM and may queue additional work for multi-step transitions. `ci_otg_fsm_irq` converts OTGSC and USBSTS/PORTSC events into FSM variables and queued work.

## Dependencies
It depends on Linux OTG FSM APIs, USB gadget/HCD APIs, regulators, runtime PM, hrtimers, ChipIdea register helpers, and OTGSC/USBSTS/PORTSC bit definitions.

## Integration Points
`otg.c` calls FSM work from the OTG workqueue. `core.c` invokes the FSM IRQ path before normal role IRQ handling and starts the FSM after probe. Host/gadget role transitions are performed through `ci_role_stop/start` in FSM callbacks.

## Risks
Timer ordering is delicate; the next-timer selection in delete/expiry paths must choose the nearest expiry or FSM timing becomes wrong. Some FSM callbacks call runtime PM put/get and role changes, so missing balance can suspend active hardware. Sysfs writes accept only very small inputs and return `-1` on oversized writes, which is unusual but local. FSM mode should not run B-device transitions without a bound gadget driver.

## Test/Build Signals
Build requires `CONFIG_USB_OTG_FSM`. Runtime signals include sysfs `inputs` group creation, SRP data pulse behavior, HNP role transitions, OTG state debug output, and no timer leaks after module removal.
