# Research: sources/linux/drivers/media/usb/em28xx/em28xx-camera.c

## Purpose

`em28xx-camera.c` handles image sensor detection and initialization for em28xx webcam-style devices. It probes known Micron/Aptina and OmniVision sensors over I2C, records the detected sensor type in `dev->em28xx_sensor`, and configures bridge/video parameters needed by the V4L2 side of the driver.

This file does not register a USB driver or a full media pipeline on its own. It is called by the card setup path when a board may be a webcam, and `em28xx_init_camera()` is exported for the V4L2 extension to instantiate/configure sensor subdevices and select bridge input modes.

## Important APIs and Data Structures

- `micron_sensor_addrs[]` lists possible 7-bit I2C addresses for Micron sensors such as MT9V111, MT9M001, MT9M011, MT9V011, MT9D011, and related variants.
- `omnivision_sensor_addrs[]` lists possible 7-bit I2C addresses for OmniVision sensors such as OV2640, OV7725, OV7670, and OV965x.
- `em28xx_probe_sensor_micron()` reads and validates a Micron chip ID, then maps supported IDs to `EM28XX_MT9M111`, `EM28XX_MT9V011`, or `EM28XX_MT9M001`.
- `em28xx_probe_sensor_omnivision()` validates the OmniVision manufacturer ID and maps product ID `0x2642` to `EM28XX_OV2640`; other known products are reported but left unsupported.
- `em28xx_detect_sensor()` is the public detection helper that tries Micron first and OmniVision second.
- `em28xx_init_camera()` configures the detected sensor, bridge clock, V4L2 sensor dimensions, `vinmode`, and `vinctl`.

The file also contains temporary direct-register initialization helpers:

- `em28xx_initialize_mt9m111()` sends a short reset/default sequence to MT9M111-class sensors.
- `em28xx_initialize_mt9m001()` sends a larger reset and size/configuration sequence to MT9M001-class sensors.

Both helpers are marked as FIXME replacements for proper sensor drivers and do not create media graph sensor entities.

## Control Flow

Detection starts with `em28xx_detect_sensor()`. It calls `em28xx_probe_sensor_micron()`, which iterates the Micron address list, sets the default I2C client's address, reads register `0x00`, byte-swaps the little-endian word into a big-endian ID, reads register `0xff`, and requires both reads to match. Recognized supported IDs update `dev->em28xx_sensor`; recognized but unsupported IDs are logged while leaving the sensor as `EM28XX_NOSENSOR`.

If Micron probing returns an error and no sensor was selected, `em28xx_detect_sensor()` calls `em28xx_probe_sensor_omnivision()`. That probe iterates OmniVision addresses, reads manufacturer ID bytes from `0x1c` and `0x1d`, requires `0x7fa2`, then reads product ID bytes from `0x0a` and `0x0b`. Only OV2640 is assigned a supported em28xx sensor enum.

Initialization in `em28xx_init_camera()` switches on `dev->em28xx_sensor`:

- `EM28XX_MT9V011`: creates an `mt9v011` V4L2 I2C subdevice with platform xtal data, sets resolution 640x480, lowers bridge XCLK to 4.3 MHz, and selects RGB8 GRBG input mode.
- `EM28XX_MT9M001`: sets resolution 1280x1024, sends the local direct-register initialization sequence, and selects RGB8 BGGR input mode.
- `EM28XX_MT9M111`: sets resolution 640x512, sets bridge XCLK to 48 MHz, sends the local direct-register initialization sequence, and selects YUV422 UYVY input mode.
- `EM28XX_OV2640`: creates an `ov2640` SCCB subdevice, requests active 640x480 YUYV pad format, sets bridge XCLK to 24 MHz, and selects YUV422 YUYV input mode.

Unsupported or missing sensors return `-EINVAL`; failed subdevice creation returns `-ENODEV`.

## Dependencies

This file depends on:

- `em28xx.h` for `struct em28xx`, `struct em28xx_v4l2`, sensor enum values, VIN mode constants, and register constants.
- Linux I2C APIs: `i2c_master_send()`, `i2c_smbus_read_word_data()`, and `i2c_smbus_read_byte_data()`.
- V4L2 subdevice helpers: `v4l2_i2c_new_subdev_board()` and `v4l2_subdev_call()`.
- Sensor-specific public definitions from `<media/i2c/mt9v011.h>` and the string subdevice names `"mt9v011"` and `"ov2640"`.
- Bridge register write helper `em28xx_write_reg()` from the core.

## Integration Points

`em28xx-cards.c` calls `em28xx_detect_sensor()` during `em28xx_card_setup()` when `dev->is_webcam` is true. Detection can refine a generic webcam model, for example selecting `EM2820_BOARD_SILVERCREST_WEBCAM` for MT9V011 or `EM2750_BOARD_UNKNOWN` for MT9M001/MT9M111.

`em28xx_init_camera()` is exported and expected to be called after the V4L2 state exists (`dev->v4l2` must be valid). It writes into `dev->v4l2->sensor_xres`, `sensor_yres`, `sensor_xtal`, `vinmode`, and `vinctl`, so later V4L2 capture setup relies on these fields.

Sensor probing mutates `dev->i2c_client[dev->def_i2c_bus].addr`. Callers must account for the detected address being left in the default client for later subdevice creation.

## Risks

- Several detected sensors are logged as known but unsupported, leaving `EM28XX_NOSENSOR`. Devices with those sensors will be treated as not having usable camera support.
- MT9M001 and MT9M111 initialization is direct I2C register programming rather than proper V4L2 sensor subdevice registration; comments note these sensors are absent from the media graph.
- Resolution support is conservative and partly hard-coded. OV2640 is limited to 640x480 here despite supporting higher resolutions, with comments noting required clock/output-format work for UXGA.
- Probe methods depend on specific register semantics and byte order. The Micron path assumes little-endian SMBus word reads and validates by comparing ID registers `0x00` and `0xff`.
- Failed `i2c_master_send()` calls in the direct initialization helpers are ignored, so partial sensor configuration may not surface as an immediate error.
- `em28xx_init_camera()` assumes `dev->v4l2`, the default I2C adapter, and the default I2C client are initialized.

## Test and Build Signals

Build signals include successful resolution of V4L2, I2C, MT9V011, and OV2640 interfaces when the relevant media components are enabled. Since `em28xx_init_camera()` is exported, module builds should catch missing symbol or configuration issues.

Runtime test signals are kernel logs reporting "sensor ... detected", "unsupported sensor detected", or "No sensor detected". For supported sensors, V4L2 initialization should create the expected subdevice for MT9V011 or OV2640, set bridge XCLK, and produce frames in the configured bus format. Regression tests should cover unknown sensors, I2C read failures, and the transition from generic webcam model detection into camera initialization.
