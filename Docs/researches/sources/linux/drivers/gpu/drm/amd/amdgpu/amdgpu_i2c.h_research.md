# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_i2c.h

## Purpose
`amdgpu_i2c.h` declares the public AMDGPU I2C helper interface used by legacy display and connector code.

## Important APIs/Data Structures
- `amdgpu_i2c_create` creates an I2C channel from a DRM device, AMDGPU I2C bus record, and name.
- `amdgpu_i2c_destroy` is declared as the destroy hook for an I2C channel.
- `amdgpu_i2c_init` and `amdgpu_i2c_fini` initialize and tear down device bus state.
- `amdgpu_i2c_lookup` returns a previously registered channel matching a bus record.
- The declarations depend on `struct amdgpu_i2c_chan`, `struct drm_device`, `struct amdgpu_i2c_bus_rec`, and `struct amdgpu_device`.

## Control Flow
The header itself contains no implementation. Display initialization calls `amdgpu_i2c_init`, BIOS parsing or helper code creates channels with `amdgpu_i2c_create`, connector code looks them up for DDC/router use, and teardown calls `amdgpu_i2c_fini` or destroy paths.

## Dependencies
It assumes AMDGPU display and DRM types are provided by includers. The implementation file depends on Linux I2C core and ATOMBIOS helpers, but this header only exposes the AMDGPU-facing signatures.

## Integration Points
This interface is used by legacy connector probing, EDID reads, ATOMBIOS I2C setup, and router mux selection. It is not the DC display stack itself, but compatibility and older display paths rely on it.

## Risks
The header declares `amdgpu_i2c_destroy`, but the listed implementation file only clears stored bus pointers with devm-managed adapters; callers must match the actual lifecycle used by the broader driver. Missing or NULL channels must be handled by connector code.

## Test/Build Signals
Build signals include all display users resolving these prototypes. Runtime signals include successful I2C adapter creation, bus lookup by ID, and correct cleanup without dangling `adev->i2c_bus` pointers.
