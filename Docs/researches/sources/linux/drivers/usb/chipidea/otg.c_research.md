# Research: sources/linux/drivers/usb/chipidea/otg.c

## Purpose
`otg.c` handles ChipIdea OTGSC register access, external connector overrides, non-FSM role switching, VBUS connect/disconnect handling, and OTG workqueue setup/teardown.

## Important APIs/Data Structures
Important functions are `hw_read_otgsc`, `hw_write_otgsc`, `ci_otg_role`, `ci_handle_vbus_change`, `ci_handle_id_switch`, `ci_hdrc_otg_init`, and `ci_hdrc_otg_destroy`. It uses `struct ci_hdrc_cable` from platform data to synthesize OTGSC ID/VBUS bits when extcon or USB role switch is used.

## Control Flow
`hw_read_otgsc` reads the hardware OTGSC register, then overlays external VBUS and ID status/change/enable bits. `hw_write_otgsc` updates external cable state and avoids enabling hardware IRQ bits when external notifiers own events, then writes through with status-bit handling. ID changes call `ci_handle_id_switch`, which stops the current role, optionally waits for VBUS to fall before gadget start, starts the new role, and handles pending VBUS. OTG work processes FSM work first if enabled, then runtime-resumes and handles queued ID/VBUS events.

## Dependencies
It depends on USB OTG/gadget APIs, ChipIdea register helpers, OTGSC bit masks, and optional OTG FSM support.

## Integration Points
`core.c` calls these helpers from IRQ handling, probe initialization, and role selection. Extcon and USB role switch events are normalized through the same OTGSC read/write path, making core logic independent of hardware versus external connector source.

## Risks
Role switching requires `ci->mutex` and careful VBUS sequencing; starting gadget before VBUS falls can confuse hosts. External connector emulation must clear `changed` flags exactly when status bits are acknowledged. `ci_otg_queue_work` disables IRQ and reenables it only if queueing fails or work completes.

## Test/Build Signals
Runtime signals include ID/VBUS extcon events producing role changes, hardware OTGSC events still working without extcon, gadget VBUS connect/disconnect matching OTGSC_BSV, and workqueue teardown not leaving IRQs disabled.
