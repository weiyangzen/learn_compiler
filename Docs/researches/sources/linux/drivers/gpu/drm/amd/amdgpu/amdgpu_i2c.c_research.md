# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_i2c.c

## Purpose
`amdgpu_i2c.c` implements legacy AMDGPU display I2C/DDC support. It creates hardware or bit-banged I2C adapters from ATOM BIOS bus records, manages GPIO pin ownership for software I2C, initializes legacy bus lists, looks up buses by ID, and switches DDC or clock/data router muxes through I2C register writes.

## Important APIs/Data Structures
- Bit-bang callbacks: `amdgpu_i2c_pre_xfer`, `amdgpu_i2c_post_xfer`, `amdgpu_i2c_get_clock`, `amdgpu_i2c_get_data`, `amdgpu_i2c_set_clock`, and `amdgpu_i2c_set_data`.
- `amdgpu_atombios_i2c_algo` maps hardware I2C transfers to ATOMBIOS helpers.
- `amdgpu_i2c_create` allocates and registers an `amdgpu_i2c_chan` adapter.
- `amdgpu_i2c_init` and `amdgpu_i2c_fini` manage legacy ATOM/OEM I2C setup and bus pointers.
- `amdgpu_i2c_lookup` finds a bus with a matching `i2c_id`.
- Router helpers: `amdgpu_i2c_router_select_ddc_port` and `amdgpu_i2c_router_select_cd_port`.

## Control Flow
Creation skips MM I2C buses when hardware I2C is disabled, copies the BIOS bus record, initializes adapter fields and mutex, then chooses ATOM hardware transfer or Linux i2c-bit GPIO transfer. Bit-bang pre-transfer locks the channel mutex, switches pads to DDC mode, clears output values, makes pins inputs, and masks GPIO pins for software control. Post-transfer unmasks pins and unlocks. Router selection checks router validity and bus presence, then reads/writes control registers at offsets `0x3` and `0x1` to select the requested mux state.

## Dependencies
The file includes PCI, DRM EDID, AMDGPU DRM UAPI, `amdgpu.h`, `amdgpu_i2c.h`, ATOMBIOS headers, DisplayPort ATOM helpers, and ATOMBIOS I2C helpers. It depends on Linux I2C core, i2c-bit algorithm support, MMIO register access, connector/router metadata, and module parameter `amdgpu_hw_i2c`.

## Integration Points
Display connector probing uses these adapters for DDC/EDID and router control. Legacy non-DC display paths call ATOMBIOS I2C initialization; select Polaris DC paths use OEM I2C initialization. The bus records come from BIOS parsing, while router selection is driven by connector state.

## Risks
GPIO register masks from BIOS must be correct; wrong masks can drive pins incorrectly or break DDC. Mutex locking is tied to pre/post transfer, so every bit-bang transfer must balance these callbacks. Hardware I2C may be disabled by module parameter, causing buses to be absent. Router writes ignore failures after early return and do not retry, so mux selection can silently fail.

## Test/Build Signals
Runtime signals include adapter registration success, EDID/DDC reads, I2C transfer errors logged with register addresses, and correct router behavior for connectors with muxes. Build signals include i2c-bit and ATOMBIOS helper availability.
