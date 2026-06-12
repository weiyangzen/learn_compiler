# Research: sources/linux/include/linux/device-mapper.h

## Purpose
`device-mapper.h` declares the public in-kernel interface for Device Mapper targets, mapped devices, tables, target registration, I/O mapping callbacks, status/message handling, DAX hooks, zoned support, and logging/math helpers.

## Important APIs/data structures
`enum dm_queue_mode` identifies bio, request, and DAX bio modes. `struct target_type` is the target driver vtable with constructor/destructor, map/endio, request clone/release, suspend/resume, status/message, ioctl, zoned, busy, device iteration, queue-limit, and DAX callbacks. `struct dm_target` describes a table segment, limits, per-I/O data, private target data, error string, and feature booleans for flush, discard, zoned, swap, remap accounting, integrity, and related behavior.

Other important types include `struct dm_dev`, `struct dm_arg_set`, `struct dm_arg`, `struct mapped_device`, `struct dm_table`, and zoned `struct dm_report_zones_args`. APIs cover device acquisition, target registration, argument parsing, mapped-device lifecycle, suspend/resume, events, geometry, table creation/add/complete/destroy/swap, live table references, and queue helpers.

## Control flow
A target module defines a `target_type`, registers it, parses table arguments in its constructor, opens underlying devices, maps bios or requests through callbacks, completes I/O through endio hooks, reports status/messages, and unregisters on exit. Device Mapper core creates mapped devices, builds tables, completes and swaps them under suspension, and dispatches I/O to targets.

## Dependencies
The header depends on block layer bios/requests/queue limits, dm ioctl structures, DAX access mode, ratelimited printk, zoned block-device configuration, crypto profiles, and sector math helpers.

## Integration points
It integrates target modules with block devices, DAX devices, zoned block reporting, queue-limit stacking, ioctl forwarding, uevents, early `dm-mod.create=` parsing, and module init/exit through `module_dm()`.

## Risks
Target callback return codes have precise meanings; returning the wrong map/endio code can lose, requeue, or double-complete I/O. Feature flags affect table-wide constraints and must accurately describe target behavior. Underlying devices opened with `dm_get_device()` must be released. Zoned and DAX callbacks are configuration-sensitive.

## Test/build signals
Build signals include target modules compiling with callback signatures across zoned and non-zoned builds. Runtime signals include table load/reload, suspend/resume, I/O remapping, flush/discard/write-zeroes behavior, status output, messages, device iteration, DAX direct access, and zoned reporting tests.
