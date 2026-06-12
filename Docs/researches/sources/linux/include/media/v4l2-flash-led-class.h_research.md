# Research: sources/linux/include/media/v4l2-flash-led-class.h

## Purpose
`v4l2-flash-led-class.h` declares helpers that expose LED flash class devices as V4L2 flash or indicator subdevices with V4L2 controls. It bridges LED subsystem flash/indicator devices into the V4L2 subdevice and control framework.

## Important APIs/Data Structures
`struct v4l2_flash_ctrl_data` pairs a `v4l2_ctrl_config` with the V4L2 flash control ID it initializes. `struct v4l2_flash_ops` supplies optional hardware-specific operations for external strobe control and intensity/brightness conversions. `struct v4l2_flash_config` names the media entity, provides non-flash strobe intensity constraints, supported flash-fault bits, and external-strobe capability.

`struct v4l2_flash` stores the wrapped LED flash class device, optional indicator LED class device, V4L2 flash ops, embedded `v4l2_subdev`, control handler, and control pointer array. Helpers convert from embedded subdevice or control handler back to `v4l2_flash`.

## Control Flow
When `CONFIG_V4L2_FLASH_LED_CLASS` is enabled, a driver calls `v4l2_flash_init()` for a flash LED or `v4l2_flash_indicator_init()` for an indicator LED, passing device/fwnode, LED class device, optional ops, and configuration. The helper creates the V4L2 subdevice and its controls. `v4l2_flash_release()` releases that wrapper. When the config option is disabled, init helpers return NULL and release is a no-op.

## Dependencies
The header includes `media/v4l2-ctrls.h` and `media/v4l2-subdev.h`, and forward-declares LED flash/class devices plus `enum led_brightness`.

## Integration Points
This is an adapter between Linux LED flash classes, V4L2 controls, V4L2 subdevices, fwnode association, and media-entity naming. Control callbacks can recover their `v4l2_flash` context through `v4l2_ctrl_to_v4l2_flash()`.

## Risks
Callers must handle feature-disabled builds where initialization returns NULL rather than an `ERR_PTR`. In enabled builds, errors are encoded with `ERR_PTR`, so callers must use `IS_ERR()`/`PTR_ERR()`. Conversion functions assume the embedded object layout is valid. Brightness/intensity conversion correctness is device-specific.

## Test/Build Signals
Build should cover `CONFIG_V4L2_FLASH_LED_CLASS` enabled and disabled. Runtime signals include successful subdevice/control creation, correct flash-fault control exposure, valid external strobe behavior when advertised, correct brightness/intensity conversion, and clean release.
