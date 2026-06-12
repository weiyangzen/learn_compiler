# Research: sources/linux/drivers/media/i2c/alvium-csi2.h

## Purpose
This header defines the private register map, feature flags, format identifiers, control state, and main device state used by the Alvium CSI-2 V4L2 subdevice driver.

## Important APIs/data structures
- `REG_BCRM_V4L2_*()` marks BCRM-relative CCI register IDs and encodes their access width.
- `REG_BCRM_*` macros define BCRM offsets for version discovery, CSI-2 setup, acquisition, image geometry, pixel format, exposure, gain, white balance, color controls, and device temperature.
- `REG_GENCP_*` macros define mode-switch and handshake registers outside BCRM.
- `enum alvium_bcrm_mode`, `enum alvium_mipi_fmt`, `enum alvium_av_bayer_bit`, and `enum alvium_av_mipi_bit` enumerate firmware modes and supported data-format availability bits.
- `struct alvium_avail_feat`, `struct alvium_avail_mipi_fmt`, and `struct alvium_avail_bayer` model packed capability registers.
- `struct alvium_pixfmt` maps a V4L2 media-bus code to MIPI data type, Bayer register value, and availability bits.
- `struct alvium_ctrls`, `struct alvium_mode`, and `struct alvium_dev` hold V4L2 controls, active/default image geometry, parsed endpoint data, BCRM-derived limits, runtime format table, and streaming state.
- `sd_to_alvium()` and `ctrl_to_sd()` convert V4L2 objects back to driver-private state.

## Control flow
The header has no executable control flow beyond inline container helpers. The `.c` file uses its register constants to read the camera's BCRM base address, then all `REG_BCRM_V4L2` addresses are translated to absolute CCI addresses before reads or writes. Capability bitfield structures are filled from BCRM inquiry registers, which then gate format-table construction and control creation.

## Dependencies
It includes kernel, regulator, V4L2 CCI, V4L2 common, V4L2 controls, V4L2 fwnode, and V4L2 subdev headers. It relies on CCI register encoding macros, `GENMASK_ULL()`, `BIT()`, V4L2 media-bus types, fwnode endpoint structures, and regulator declarations.

## Integration points
This is a private companion to `alvium-csi2.c`, not a public userspace ABI. Its structures connect hardware-discovery results with control registration, pad format enumeration, runtime PM, and acquisition setup. The register definitions are the driver's contract with Alvium firmware's BCRM/GenCP register layout.

## Risks
The packed capability structures use C bitfields over `u64` or `u8`, so portability depends on the kernel/compiler bit ordering matching the register interpretation expected by the driver. BCRM-relative register macros share bit 31 as a software marker, so callers must clear it before issuing CCI operations. `struct alvium_dev` stores many min/max/inc values read from hardware; uninitialized or invalid discovery values can propagate into V4L2 control ranges.

## Test/build signals
Build coverage comes from `alvium-csi2.c` including this header and compiling all referenced fields and register macros. Runtime validation is indirect: BCRM reads decode sensible capability bits, V4L2 controls have sane ranges, format enumeration only exposes advertised modes, and register writes reach the correct absolute BCRM offsets.
