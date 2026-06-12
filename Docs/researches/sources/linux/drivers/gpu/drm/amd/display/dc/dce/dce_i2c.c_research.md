# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dce/dce_i2c.c

## Purpose
Provides the top-level DCE I2C submission path and OEM I2C device detection helper. It chooses a hardware I2C engine when possible and falls back to software bit-banged I2C over GPIO DDC pins.

## Important APIs/data structures
- `dce_i2c_oem_device_present()` checks BIOS firmware OEM I2C metadata against a requested slave address.
- `dce_i2c_submit_command()` validates inputs, acquires a hardware engine, submits through `dce_i2c_submit_command_hw()`, or falls back to `dce_i2c_submit_command_sw()`.
- Uses `struct resource_pool`, `struct ddc_service`, `struct ddc`, `struct i2c_command`, `struct dce_i2c_hw`, and stack-allocated `struct dce_i2c_sw`.

## Control flow
OEM detection exits early if firmware does not advertise OEM I2C, then asks BIOS for I2C info for the generic object id and compares the slave address. Command submission checks null DDC/command pointers, tries `acquire_i2c_hw_engine(pool, ddc)`, returns the hardware result if acquired, otherwise constructs a minimal SW engine context and tries `dce_i2c_engine_acquire_sw()` followed by software submission.

## Dependencies
Includes `dce_i2c.h` and `reg_helper.h`; through the header it depends on hardware and software I2C backends plus core DC/DDC types. It relies on BIOS callbacks for OEM device information and GPIO/DDC acquisition in backend code.

## Integration points
Display code that needs DDC/EDID-style I2C can call this generic entry without choosing HW versus SW. Resource-pool state such as `hw_i2cs[]` and `i2c_hw_buffer_in_use` is managed by the hardware backend.

## Risks
Fallback behavior can mask hardware acquisition failures, making timing differences visible only at runtime. `pool` is unused in OEM detection except for signature compatibility. Stack-created software engine must be fully initialized by acquisition and speed setup before use.

## Test/build signals
Build signal is compilation with both backend headers. Runtime signals include successful EDID/DDC reads over hardware I2C, software fallback on unsupported/busy hardware, and correct OEM I2C slave-address matching. No file-local tests exist.
