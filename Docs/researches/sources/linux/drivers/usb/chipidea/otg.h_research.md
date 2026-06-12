# Research: sources/linux/drivers/usb/chipidea/otg.h

## Purpose
`otg.h` declares ChipIdea OTG helper functions and defines the common queueing helper used to process ID/VBUS/OTG FSM events.

## Important APIs/Data Structures
Declared APIs are `hw_read_otgsc`, `hw_write_otgsc`, `ci_hdrc_otg_init`, `ci_hdrc_otg_destroy`, `ci_otg_role`, `ci_handle_vbus_change`, and `ci_handle_id_switch`. The inline `ci_otg_queue_work` disables the controller IRQ, queues `ci->work` on `ci->wq`, and reenables the IRQ if the work was already queued.

## Control Flow
The header-level flow is limited to `ci_otg_queue_work`. This helper is central to deferred OTG processing because top-half IRQ paths and timer callbacks should not perform full role transitions directly.

## Dependencies
It depends on `struct ci_hdrc` fields from `ci.h`, Linux workqueue APIs, and IRQ control helpers.

## Integration Points
`core.c`, `otg.c`, and `otg_fsm.c` call `ci_otg_queue_work` after ID, VBUS, timer, SRP, or FSM state changes. The function assumes `ci_hdrc_otg_init` has initialized `ci->work` and `ci->wq`.

## Risks
Calling `ci_otg_queue_work` before OTG initialization would dereference an uninitialized workqueue. Since it disables IRQs before queueing, every queued work path must eventually reenable the IRQ. Repeated events while work is already pending are coalesced, so event flags in `struct ci_hdrc` must preserve all necessary information.

## Test/Build Signals
Build signals are simple prototype resolution. Runtime signals include no stuck disabled IRQ after rapid ID/VBUS changes, and correct role handling when multiple OTG events coalesce into one work item.
