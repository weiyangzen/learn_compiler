# Research: sources/linux/drivers/media/i2c/ccs/ccs-core.c

## Purpose

`ccs-core.c` is the main V4L2 I2C camera sensor driver for MIPI CCS, SMIA, and SMIA++ sensors. It owns device probing, runtime power management, sensor identification, CCS capability-limit discovery, PLL setup, media-pad topology, V4L2 controls, format negotiation, crop/compose handling, stream start/stop sequencing, sysfs attributes, and driver registration.

## Important APIs/Data Structures

- `struct ccs_sensor` from `ccs.h` is the central runtime object; this file fills its subdevices, hardware config, regulators, clock, GPIOs, regmap, limits, frame formats, controls, module info, PLL state, and parsed static-data containers.
- `ccs_limit_offsets[]` maps logical `CCS_L_*` limit IDs to offsets in the contiguous `sensor->ccs_limits` buffer.
- `ccs_replace_limit()` and `ccs_get_limit()` are exported within this driver subset for quirks and users of `CCS_LIM()`/`CCS_LIM_AT()`.
- `ccs_csi_data_formats[]` maps media bus codes to raw bit depth, compressed bit depth, and Bayer pixel order.
- V4L2 operations are exposed through `ccs_video_ops`, `ccs_pad_ops`, `ccs_sensor_ops`, `ccs_ops`, and internal ops for subdevice state initialization and registration callbacks.
- The I2C binding is `ccs_i2c_driver`, with ACPI IDs, OF compatible strings, and runtime PM callbacks.

## Control Flow

- Module init validates and precomputes `ccs_limit_offsets[]` from the generated `ccs_limits[]` table, then registers the I2C driver.
- Probe reads firmware-node endpoint data, allocates the sensor object, sets up regulators/clock/GPIO/regmap, powers the sensor, identifies the module, optionally loads sensor and module static firmware blobs, reads all CCS limits, applies quirks, configures PLL metadata, discovers supported media bus formats and link frequencies, creates media subdevices, initializes controls, writes manufacturer-specific registers, enables runtime PM, and registers the source subdevice asynchronously.
- Power-on enables regulators and clock, releases reset or performs software reset, optionally changes CCI address, writes basic compression/extclk/lane/signalling/standby/PHY settings, writes static-data manufacturer registers, and runs post-power quirks.
- Streaming start restores controls through PM, writes data format, binning, PLL, analog crop, digital crop, scaling, output size, optional flash strobe, pre-stream quirks, and finally `MODE_SELECT = STREAMING`.
- Streaming stop writes software standby, runs post-stream quirks, and drops the runtime PM reference.
- Format and selection operations propagate dimensions through the pixel array, binner, optional scaler, and source node while keeping even dimensions and sensor limit constraints.

## Dependencies

- Internal dependencies: `ccs.h`, `ccs-limits.h`, `ccs-regs.h`, `ccs-reg-access.h`, `ccs-data.h`, `ccs-quirk.h`.
- Kernel media dependencies: V4L2 subdev, controls, fwnode parsing, media entities, CSI-2 data types, CCI regmap helpers.
- Device dependencies: regulators named `vcore`, `vio`, `vana`; sensor clock; optional reset or xshutdown GPIO; firmware files under `ccs/`; firmware-node endpoint link frequencies and bus config.
- PLL calculation is delegated through `struct ccs_pll` and `ccs_pll_calculate()` from the included PLL interface.

## Integration Points

- `ccs_probe()` is the integration hub for firmware data, generated register/limit metadata, quirks, hardware description, and V4L2 registration.
- `ccs_read_all_limits()` consumes `ccs_limits[]` and `ccs_read_addr_noconv()` to populate `sensor->ccs_limits`.
- `ccs_write_msr_regs()` applies manufacturer-specific static-data registers parsed by `ccs-data.c`.
- `ccs_call_quirk()` hooks allow sensor-specific behavior during limit correction, power-on, stream-on, stream-off, and late init.
- Sysfs exposes `ident` unconditionally after probe setup and `nvm` when SMIA++ data-transfer capability exists.
- Media topology registers pixel-array, binner, optional scaler, and source subdevices connected by immutable links.

## Risks

- The probe path has many staged resources and error labels; cleanup correctness depends on each label matching the initialized state.
- `ccs_cleanup()` loops over subdevices but calls `v4l2_subdev_cleanup(&sensor->ssds[2].sd)` inside the loop, which is suspicious because it ignores `i`.
- Stream start sets `sensor->streaming |= streams_mask` even if the final `MODE_SELECT` write fails, because the return value is not checked before setting the flag.
- Limit-buffer addressing depends on generated `ccs_limits[]` and module-init offset construction remaining exactly aligned with `CCS_L_*` numeric IDs.
- Format negotiation depends on `valid_link_freqs` bits being nonzero for each exposed compressed bpp; malformed firmware/device limits can remove all formats.
- Runtime PM and control restoration are tightly coupled; failures during `ccs_pm_get_init()` must leave PM usage counts balanced.

## Test/Build Signals

- Build signal is successful compilation of this driver with the media, V4L2 subdev, CCI, runtime PM, regulator, clock, GPIO, firmware, and fwnode APIs enabled.
- Probe-time signals include successful endpoint parsing, firmware parsing when firmware is present, limit reads, format discovery, control initialization, media entity initialization, and async subdevice registration.
- Runtime signals include successful `VIDIOC_SUBDEV_ENUM_MBUS_CODE`, format/selection propagation, stream enable/disable, sysfs `ident`, optional sysfs `nvm`, and absence of PM imbalance warnings.
