# Research: sources/linux/drivers/gpu/drm/radeon/radeon_i2c.c

## Purpose
This file implements Radeon display I2C/DDC support. It probes EDID availability, creates per-connector I2C adapters, selects between bit-banged GPIO I2C, legacy hardware I2C, AtomBIOS hardware I2C, and DP AUX-backed DDC, and provides byte helpers for router/mux programming.

## Important APIs/data structures
- `radeon_ddc_probe()` performs a DDC address transaction and validates the EDID header.
- `radeon_i2c_create()`, `radeon_i2c_add()`, `radeon_i2c_lookup()`, `radeon_i2c_destroy()`, `radeon_i2c_init()`, and `radeon_i2c_fini()` manage `struct radeon_i2c_chan` instances.
- `struct radeon_i2c_bus_rec` supplies GPIO register addresses, masks, HPD id, Atom id, and hardware-I2C capability flags.
- `pre_xfer()`, `post_xfer()`, `get_clock()`, `get_data()`, `set_clock()`, and `set_data()` are the bit-bang callbacks.
- `r100_hw_i2c_xfer()`, `r500_hw_i2c_xfer()`, and `radeon_hw_i2c_xfer()` drive hardware engines where supported.
- `radeon_i2c_get_byte()`, `radeon_i2c_put_byte()`, `radeon_router_select_ddc_port()`, and `radeon_router_select_cd_port()` support external display routers.

## Control flow
DDC probing optionally selects a router DDC port, performs either AUX DDC or standard adapter I2C transfer, and rejects reads whose first EDID bytes are not credible. Adapter creation copies the BIOS-derived bus record into `radeon_i2c_chan`, initializes locking and adapter metadata, then chooses a hardware algorithm when forced/supported or a bit-bang algorithm otherwise. Bit-bang transfers mask GPIO pads for software use, release output values, switch pins to input, then unmask on completion. Legacy hardware transfers compute a prescale from current SCLK, program ASIC-specific pin select bits, run one-byte or chunked transfer loops with timeout polling, and restore busy/arbitration state on exit.

## Dependencies
The file depends on Linux I2C core and `i2c-algo-bit`, DRM EDID helpers, AtomBIOS I2C helpers, Radeon register macros, device family predicates, power-management state, and display router metadata from `radeon_mode.h`. It also uses `rdev->dc_hw_i2c_mutex` and `rdev->pm.mutex` to serialize hardware I2C and keep SCLK stable.

## Integration points
Connectors use the adapters created here for EDID reads, external encoder/router setup, and DP AUX DDC. `radeon_mode.h` exports these routines to connector and encoder setup code. KMS hotplug paths indirectly rely on this file when connector probing refreshes EDID or routes DDC through a mux. AtomBIOS and COMBIOS setup paths feed bus records into `radeon_i2c_add()`.

## Risks
Hardware I2C support is incomplete for multiple newer families, so the selection logic must keep falling back to bit-bang/Atom paths correctly. GPIO register programming is family-specific and can wedge DDC if masks or pin selects are wrong. The hardware loops use fixed polling counts and can return `-EIO` or `-EBUSY` on slow or contended buses. `radeon_hw_i2c` forcing is explicitly warned as a display detection risk.

## Test/build signals
Build coverage should include `CONFIG_DRM_RADEON` with I2C and DP helper support. Runtime signals are EDID detection, hotplug reprobe behavior, router-backed connectors, and logs such as failed bit I2C registration, unsupported ASIC/GPIO messages, or hardware I2C timeout errors.
