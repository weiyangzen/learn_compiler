# Research: sources/linux/drivers/video/backlight/apple_dwi_bl.c

## Purpose
This platform driver controls Apple DWI 2-wire interface backlight controllers through memory-mapped command and control registers. It targets Apple SoC devices described by device tree compatible `"apple,dwi-bl"`.

## Important APIs and Data Structures
`struct apple_dwi_bl` stores the mapped register base. Register definitions cover `DWI_BL_CTL`, `DWI_BL_CMD`, command type/data fields, send bits, little-endian data bit, and max brightness 2047. Important functions are `dwi_bl_update_status`, `dwi_bl_get_brightness`, and `dwi_bl_probe`.

## Control Flow
Probe allocates state, maps the first platform memory resource with `devm_platform_get_and_ioremap_resource`, registers a `BACKLIGHT_PLATFORM` device with linear scale and max brightness 2047, stores driver data, and initializes the backlight property from the current command register. Brightness update builds a set-brightness command with `FIELD_PREP`, writes it to the command register, then writes the combined send control bits to trigger transmission.

## Dependencies
The driver depends on platform devices, OF matching, MMIO accessors, bitfield helpers, and the backlight class. Kconfig allows `ARCH_APPLE` or compile testing.

## Integration Points
It binds through the OF table compatible `"apple,dwi-bl"` and exports brightness via the generic backlight sysfs ABI. It relies on platform resource descriptions to provide the controller register window.

## Risks
There is no explicit range clamp in `dwi_bl_update_status`; it relies on the backlight core max value. The send bit mask includes `SEND4`, which comments say is only used on Apple A9 and later, so older hardware compatibility depends on harmless handling of that bit. No remove callback is needed because resources are devm-managed.

## Test and Build Signals
Signals include build with `CONFIG_BACKLIGHT_APPLE_DWI`, OF match probing, valid MMIO resource mapping, reading current brightness from `DWI_BL_CMD`, sysfs writes from 0 to 2047, and suspend/resume updates via `BL_CORE_SUSPENDRESUME`.
