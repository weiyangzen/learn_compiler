# Research: sources/linux/drivers/media/pci/mantis/mantis_evm.c

## Purpose
`mantis_evm.c` handles event-manager work for the Mantis CA/HIF path, translating GPIO/GPIF interrupt state into CAM plug/unplug and DA/FR events.

## Important APIs/Data Structures
The central function is `mantis_event_cam_plugin`, and work is run through the CA-owned `hif_evm_work`. It reads `mantis->gpif_status`, updates `mantis->gpio_status`, and works with `struct mantis_ca` wait queues and state.

## Control Flow
IRQ0 in `mantis_cards.c` records GPIF status, wakes HIF writers, and schedules the event work. The event handler inspects status bits such as extension IRQ, write ACK, and timeout/error flags, then handles CAM presence and access events. It uses the shared HIF status macro and GPIO bits to infer card state.

## Dependencies
It depends on Mantis common state, CA definitions, register bits, and Linux workqueue/waitqueue behavior.

## Integration Points
This file bridges hardware IRQ status to the conditional-access stack implemented around `mantis_ca` and `mantis_hif`. It is only meaningful when the CA path is initialized by the wider Mantis driver.

## Risks
Event interpretation is register-bit sensitive; misordered clearing or stale `gpif_status` can mis-detect CAM insertion/removal. The code runs asynchronously from IRQ context and must not race teardown.

## Test/Build Signals
Build depends on CA/HIF symbols and register definitions. Runtime signals are reliable CAM insert/remove detection, no HIF wait timeouts under normal CAM access, and quiet unload with pending work drained.
