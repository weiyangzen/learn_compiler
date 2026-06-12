# Research: sources/linux/drivers/media/platform/st/stm32/stm32-dcmipp/dcmipp-common.c

## Purpose
This file provides shared DCMIPP helper functions for pad allocation and V4L2 subdevice/entity registration. It reduces duplicated setup across the input and byteproc subdevices.

## Important APIs and Data Structures
- `dcmipp_pads_init()` allocates and initializes an array of `struct media_pad` with indexes and caller-provided flags.
- `dcmipp_entity_ops` uses `v4l2_subdev_link_validate` as the default media link validator for subdevice entities.
- `dcmipp_ent_sd_register()` initializes `struct dcmipp_ent_device`, V4L2 subdevice fields, media entity pads, subdevice state, and registration with a parent `v4l2_device`.
- `dcmipp_ent_sd_unregister()` cleans up media entity state and unregisters the subdevice.

## Control Flow
Entity-specific init functions allocate their private object and call `dcmipp_ent_sd_register()` with entity name, function, pad flags, internal ops, subdev ops, and optional IRQ callbacks. The helper allocates pads, fills `ved->ent`, initializes the subdevice, sets flags for devnode/events, initializes media pads, finalizes subdevice state, registers it, and stores IRQ callback pointers. On errors it unwinds media entity and pad allocation. Release paths call `dcmipp_ent_sd_unregister()` and rely on subdevice/video release code for private allocation cleanup.

## Dependencies
The file depends on Linux allocation helpers, module metadata, media entity APIs, V4L2 subdevice registration/state APIs, and declarations in `dcmipp-common.h`.

## Integration Points
`dcmipp-input.c` and `dcmipp-byteproc.c` use this helper to register subdevices. `dcmipp-core.c` stores returned `struct dcmipp_ent_device` pointers and later uses their `ent`, `handler`, `handler_ret`, and `thread_fn` fields for media links and shared IRQ dispatch.

## Risks
Pad allocation is owned by each entity's release path; missing `dcmipp_pads_cleanup()` in a release path leaks memory. `dcmipp_ent_sd_unregister()` cleans the media entity before unregistering the subdevice, so consumers must not use entity pads afterward. The helper stores IRQ callbacks only after successful registration, so core IRQ dispatch assumes only initialized entities are present.

## Test and Build Signals
Build success validates helper declarations against all entity users. Runtime signals include subdev nodes appearing for input/byteproc, correct pad indexes/flags in media topology, successful link validation on default entity ops, and clean cleanup on probe failure or module removal without leaked pads/entities.
