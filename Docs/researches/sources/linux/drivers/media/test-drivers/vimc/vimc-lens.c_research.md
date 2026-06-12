# Research: sources/linux/drivers/media/test-drivers/vimc/vimc-lens.c

## Purpose
`vimc-lens.c` implements a simple virtual lens subdevice for VIMC. It exposes a focus control and can be connected as an ancillary entity to virtual sensors.

## Important APIs and Data Structures
`vimc_lens_device` embeds `vimc_ent_device`, `v4l2_subdev`, a control handler, and the current `focus_absolute` value. The key control is `V4L2_CID_FOCUS_ABSOLUTE`, bounded by `VIMC_LENS_MAX_FOCUS_POS` and `VIMC_LENS_MAX_FOCUS_STEP`. Entry points are `vimc_lens_add()` and `vimc_lens_release()` via `vimc_lens_type`.

## Control Flow
Entity add allocates the lens, initializes a one-control handler, registers a padless subdev with entity function `MEDIA_ENT_F_LENS`, and returns the embedded entity device. Control writes update the stored focus position. Release frees controls, cleans up the subdev and media entity, and releases memory.

## Dependencies
The file depends on V4L2 controls, events, subdev APIs, and VIMC common registration helpers.

## Integration Points
`vimc-core.c` creates Lens A and Lens B and wires them to Sensor A and Sensor B through ancillary links. Userspace can enumerate the ancillary relation and manipulate focus controls through the subdev node.

## Risks
The focus value is stored but not consumed by sensor frame generation, so it is a control/API test surface rather than a visual effect. The subdev has zero pads, making it dependent on ancillary-link support for graph visibility. Any future visual focus simulation would need a new integration with sensor or processing code.

## Test and Build Signals
Build should resolve `vimc_lens_type` into the aggregate VIMC module. Runtime checks should confirm lens subdev registration, ancillary links from sensors, control enumeration, set/get of focus absolute, and clean release on module unload.
