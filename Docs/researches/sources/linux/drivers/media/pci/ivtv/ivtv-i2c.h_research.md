# Research: sources/linux/drivers/media/pci/ivtv/ivtv-i2c.h

## Purpose
`ivtv-i2c.h` declares the internal I2C adapter and subdevice registration APIs for the ivtv driver. It is the interface used by probe/card setup code to create I2C subdevices, search for registered hardware blocks, instantiate legacy IR receivers, and remove the adapter.

## Important APIs/Data Structures
- `void ivtv_i2c_new_ir_legacy(struct ivtv *itv)` probes legacy IR receiver clients after normal subdevices.
- `int ivtv_i2c_register(struct ivtv *itv, unsigned idx)` registers a subdevice corresponding to one `IVTV_HW_BIT_*` index.
- `struct v4l2_subdev *ivtv_find_hw(struct ivtv *itv, u32 hw)` returns a registered subdevice by hardware group ID.
- `int init_ivtv_i2c(struct ivtv *itv)` initializes and registers the I2C adapter.
- `void exit_ivtv_i2c(struct ivtv *itv)` deletes the I2C adapter.

## Control Flow
The header itself has no runtime flow. `ivtv-driver.c` calls `init_ivtv_i2c()` during probe, uses `ivtv_i2c_register()` while walking card hardware bits, optionally calls legacy IR probing, uses `ivtv_find_hw()` to cache key subdevice pointers, and calls `exit_ivtv_i2c()` on failure/removal.

## Dependencies
It assumes `struct ivtv` and `struct v4l2_subdev` are visible from including code. The implementation depends on I2C core and V4L2 subdevice APIs, but the header only exposes prototypes.

## Integration Points
- Card metadata in `ivtv-cards.h` determines which indices are passed to `ivtv_i2c_register()`.
- Driver initialization and teardown rely on `init_ivtv_i2c()` and `exit_ivtv_i2c()`.
- Routing, controls, and stream code consume subdevice pointers returned by `ivtv_find_hw()`.
- IR support depends on `ivtv_i2c_new_ir_legacy()` when card definitions do not explicitly describe IR hardware.

## Risks
Callers must pass valid hardware bit indices and an initialized `struct ivtv` with mapped registers and selected card metadata. Calling `ivtv_find_hw()` before subdevice registration returns `NULL`, which many later paths may not tolerate. Prototype changes affect driver probe and subdevice integration.

## Test/Build Signals
Compilation validates declaration consistency. Runtime validation includes I2C adapter creation, hardware subdevice discovery by `grp_id`, legacy IR probing only when needed, and clean adapter teardown.
