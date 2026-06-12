# Research: sources/linux/drivers/auxdisplay/line-display.c

## Purpose
Implements the generic line-display core for short character or segment displays. It manages message storage, scrolling, sysfs attributes, optional segment maps, and two integration modes: direct attachment to an existing device or registration as a child device.

## Important APIs/data structures
- `struct linedisp_attachment`: tracks mappings from arbitrary devices to `struct linedisp` instances.
- `linedisp_display()`: central message update path handling clear, static display, or scrolling behavior.
- Timer callback `linedisp_scroll()` updates the visible window and rearms itself.
- Sysfs attributes: `message`, `num_chars`, `scroll_step_ms`, plus `map_seg7` / `map_seg14` when a conversion map exists.
- Public API `linedisp_attach()`, `linedisp_detach()`, `linedisp_register()`, and `linedisp_unregister()`.

## Control flow
- `linedisp_attach()` initializes an externally-owned `struct linedisp`, allocates its buffer, optional map, timer, attachment record, default message, and sysfs groups on the target device.
- `linedisp_register()` does similar setup but also allocates a unique child device name `linedisp.N` and relies on the device core for lifetime management.
- `message_store()` feeds new content into `linedisp_display()`, which stops scrolling, replaces the stored message, and either copies a static window or triggers timer-based scrolling.
- Unregister/detach remove sysfs exposure, stop the timer, and free buffers/maps/messages either directly or through the device release path.

## Dependencies
- Device core, sysfs, timers, IDA allocation, and the segment-conversion helpers in `map_to_7segment.h` and `map_to_14segment.h`.
- Hardware drivers supply `linedisp_ops.update()` and optionally `get_map_type()`.

## Integration points
- Used by segment and ASCII LCD drivers including `ht16k33.c`, `img-ascii-lcd.c`, `max6959.c`, and `seg-led-gpio.c`.
- Exposes a stable sysfs-based user interface for message updates and custom segment map overrides.

## Risks
- Attachment bookkeeping is global and list-based; misuse of direct vs child attachment flags would leak or misassociate sysfs attributes.
- Scrolling uses a timer and mutable shared buffers without extra locking, relying on the relatively simple sysfs usage model.
- `message_show()` assumes `linedisp->message` is non-NULL; the core normally seeds a default message, but consumers should preserve that assumption.

## Test/build signals
- Child-device mode yields visible `linedisp.N` devices plus sysfs attributes, which are strong runtime signals.
- `MODULE_IMPORT_NS` consumers depend on the exported namespace `LINEDISP`.
- Default boot text proves registration and initial update callbacks are working.
