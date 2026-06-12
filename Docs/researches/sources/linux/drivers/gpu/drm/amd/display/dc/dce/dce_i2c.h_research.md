# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dce/dce_i2c.h

## Purpose
Declares the top-level DCE I2C interface that combines hardware and software DDC I2C implementations behind a common submission API.

## Important APIs/data structures
- `dce_i2c_oem_device_present()` reports whether BIOS firmware describes an OEM I2C device at a given slave address.
- `dce_i2c_submit_command()` submits a multi-payload `struct i2c_command` over a `struct ddc`.
- Includes backend declarations from `dce_i2c_hw.h` and `dce_i2c_sw.h`.

## Control flow
No runtime flow is present in the header. It exposes the functions implemented in `dce_i2c.c`, where hardware acquisition is attempted before software fallback.

## Dependencies
Includes `inc/core_types.h` for resource pool, DDC, command, and DC context types. The header directly pulls in both backend headers, so users see hardware and software engine types and enums too.

## Integration points
DDC service and resource code can include this file for I2C submission without including backend files directly. The backend includes make this header the small coordination point between generic DCE I2C callers and the specific HW/SW engines.

## Risks
Because backend headers are included here, changes in low-level register structures can increase rebuild scope. The API returns only boolean success/failure, so detailed hardware status from the lower layers is not surfaced to top-level callers.

## Test/build signals
Compile-time validation comes from all callers building with the backend declarations. Runtime validation is successful use of `dce_i2c_submit_command()` across hardware-supported and fallback-only DDC pins.
