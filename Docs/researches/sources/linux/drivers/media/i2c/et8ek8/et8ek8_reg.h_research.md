# Research: sources/linux/drivers/media/i2c/et8ek8/et8ek8_reg.h

## Purpose
This header defines the shared ET8EK8 mode and register-list contract. It is the bridge between static mode data and the driver code that programs the sensor.

## Important APIs and Data Structures
- `struct et8ek8_mode` describes physical sensor geometry, output geometry, timing, max exposure, media bus format, and sensitivity.
- `struct et8ek8_reg` represents one register operation with a type, 16-bit register offset, and value.
- Register operation types include `ET8EK8_REG_8BIT`, `ET8EK8_REG_16BIT`, `ET8EK8_REG_DELAY`, and `ET8EK8_REG_TERM`.
- Reglist type constants include power lifecycle lists (`STANDBY`, `POWERON`, `RESUME`, `STREAMON`, `STREAMOFF`, `DISABLED`), normal mode lists, and feature toggles for lens shading correction and auto noise reduction.
- `struct et8ek8_reglist` embeds one `struct et8ek8_mode` followed by a flexible register array.
- `struct et8ek8_meta_reglist` carries a version string and an array of pointers to concrete reglists.
- `extern struct et8ek8_meta_reglist meta_reglist` declares the table exported by `et8ek8_mode.c`.

## Control Flow
The header has no runtime control flow. It establishes the conventions that runtime code must follow: select a `struct et8ek8_reglist`, inspect the `.type` and `.mode`, then execute `.regs` until an `ET8EK8_REG_TERM` entry.

## Dependencies
- Depends on Linux and V4L2 headers for fixed-width types, `struct i2c_client` context, `struct v4l2_fract`, and media bus format constants.
- Forward declares V4L2 pad-format enumeration types but does not define functions using them in this header.

## Integration Points
- `et8ek8_mode.c` supplies the concrete `meta_reglist`.
- Driver-side code must understand both register operation types and reglist type namespaces.
- The flexible-array layout means mode-table objects are intended to be statically initialized, not copied without knowing their register count.

## Risks
- `struct et8ek8_meta_reglist` has no explicit count; callers rely on a NULL sentinel in the pointer array.
- `struct et8ek8_reglist` has no explicit register count; callers rely on `ET8EK8_REG_TERM`.
- Register value width is implied by `.type`, so writers must not blindly send the full `u32 val`.
- The header exposes feature list constants for LSC/ANR even if a specific table file does not provide those lists.

## Test and Build Signals
- Header build validation comes from compiling every ET8EK8 source that includes it.
- ABI-style sanity checks should focus on terminator handling, flexible array traversal, and correct mapping from `ET8EK8_REG_*` type to bus write width.
- Runtime tests should verify that each selected mode's `bus_format`, `timeperframe`, and geometry agree with what the V4L2 subdevice advertises.
