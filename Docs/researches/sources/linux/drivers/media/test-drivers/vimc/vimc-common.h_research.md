# Research: sources/linux/drivers/media/test-drivers/vimc/vimc-common.h

## Purpose
`vimc-common.h` defines shared constants, structures, controls, helper prototypes, and entity type declarations for the Virtual Media Controller driver.

## Important APIs and Data Structures
Important constants include `VIMC_PDEV_NAME`, VIMC-private control IDs, frame size limits, fixed pixel-rate and blanking values, allocator types, and `VIMC_FRAME_INDEX()`. Core structs are `vimc_pix_map`, `vimc_ent_device`, `vimc_device`, `vimc_ent_type`, `vimc_ent_config`, and `vimc_sensor_device`. It declares all entity type objects and shared helper functions.

## Control Flow
The header establishes the object model used by `vimc-core.c`: each topology node is represented by a `vimc_ent_device`, and each entity type provides add, optional unregister, and release callbacks. Processing entities expose a `process_frame` callback consumed by the streamer.

## Dependencies
It includes Linux platform/slab headers, media device and V4L2 device headers, test pattern generator support, and V4L2 controls. It declares `vimc_allocator`, which is defined and controlled by `vimc-core.c`.

## Integration Points
All VIMC C files include this header. The core topology references the exported entity type objects, the streamer uses `vimc_ent_device`, capture/video link validation uses the format helpers, and sensor-specific fields are shared with the streamer for frame timing.

## Risks
Changing shared struct layouts affects every entity implementation. `vimc_sensor_device` is declared in this common header because the streamer inspects sensor timing state, creating tighter coupling between sensor and streamer internals. The colorimetry clamp macro mutates its argument and should only be used with valid format pointers.

## Test and Build Signals
Compile all VIMC objects after any header change. Useful runtime signals include successful entity registration, subdev node creation, control enumeration, and streamer frame-rate behavior based on the shared sensor timing fields.
