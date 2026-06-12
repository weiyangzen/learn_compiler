# Research: sources/linux/drivers/input/input-mt.c

## Purpose

`input-mt.c` implements the input subsystem's multitouch helper library. It allocates MT slots, tracks contacts, reports pointer emulation, drops unused contacts, assigns new contacts to slots, and provides key-based slot lookup.

## Important APIs/Data Structures

- `struct input_mt` and `struct input_mt_slot` are attached to `input_dev->mt` and store slot state, flags, frame counters, tracking ids, optional reduced cost matrix, and per-slot ABS values.
- Exported APIs include `input_mt_init_slots()`, `input_mt_destroy_slots()`, `input_mt_report_slot_state()`, `input_mt_report_finger_count()`, `input_mt_report_pointer_emulation()`, `input_mt_drop_unused()`, `input_mt_sync_frame()`, `input_mt_assign_slots()`, and `input_mt_get_slot_by_key()`.
- `input_mt_release_slots()` is private to the input core.
- Flags such as `INPUT_MT_POINTER`, `INPUT_MT_DIRECT`, `INPUT_MT_SEMI_MT`, `INPUT_MT_TRACK`, `INPUT_MT_DROP_UNUSED`, and `INPUT_MT_TOTAL_FORCE` shape behavior.

## Control Flow

Drivers call `input_mt_init_slots()` before registration. The helper allocates slots, configures `ABS_MT_SLOT` and `ABS_MT_TRACKING_ID`, sets pointer/direct properties, mirrors MT axes into legacy axes when needed, and optionally allocates a matrix for tracking assignment.

During event reporting, drivers select slots and call `input_mt_report_slot_state()` for active/inactive contacts. `input_mt_sync_frame()` may drop slots not used in the current frame, perform pointer emulation, and advance the frame counter. Pointer emulation finds the oldest active contact, reports `BTN_TOUCH`, optional finger count, legacy `ABS_X/Y`, and pressure.

For type-B tracking, `input_mt_assign_slots()` builds a distance matrix between active slots and new positions, reduces it, and chooses assignments. `input_mt_get_slot_by_key()` maps stable external keys to slots.

## Dependencies

The file depends on `linux/input/mt.h`, input core event helpers, allocation helpers, exported symbols, and `input-core-private.h`. It assumes callers use normal input event locking rules.

## Integration Points

Touchscreen and touchpad drivers use these helpers to expose MT protocol events through input core and evdev. Input core calls `input_mt_release_slots()` during inhibit/reset/unregister paths to prevent stuck contacts. Evdev can query slot values through `EVIOCGMTSLOTS`.

## Risks

Slot and frame accounting must be consistent; missing `input_mt_sync_frame()` can leave stale active contacts. Pointer emulation can misrepresent devices if flags are wrong. The assignment algorithm needs the optional tracking matrix; callers without `INPUT_MT_TRACK` get `-ENXIO`. Locking is important because private release paths call `input_handle_event()` directly under `event_lock`.

## Test/Build Signals

Build signals include exported symbol resolution for touch drivers. Runtime signals include correct `ABS_MT_SLOT`/`ABS_MT_TRACKING_ID` sequences, no stuck contacts after suspend or inhibit, legacy pointer events when requested, valid `EVIOCGMTSLOTS` responses, and stable slot assignment across moving contacts.
