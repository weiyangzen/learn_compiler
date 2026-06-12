# Research: sources/linux/drivers/media/i2c/lt6911uxe.c

## Purpose
This file implements a V4L2 subdevice driver for the Lontium LT6911UXE HDMI-to-MIPI CSI-2 bridge. It detects HDMI timings from chip registers, exposes DV timings and a CSI-2 source pad, updates format/pixel-rate state on HPD interrupts, and controls the MIPI transmitter during streaming.

## Important APIs and Data Structures
- `struct lt6911uxe` stores the V4L2 subdevice, one source pad, control handler, pixel-rate control, active DV timings, current detected mode, regmap, reset GPIO, and HPD IRQ GPIO.
- `struct lt6911uxe_mode` stores width, height, totals, media-bus code, fps, lane count, link frequency, and pixel clock.
- `lt6911uxe_timings_cap_4kp30` defines the accepted DV timings range up to 3840x2160 and 594 MHz pixel clock.
- The regmap uses CCI register helpers and an 8-bit page selector range to access 16-bit chip addresses.
- V4L2 pad ops provide format, stream enable/disable, DV timings query/set/get/enumeration/capability, frame interval helper, media-bus code enumeration, and MIPI bus config.

## Control Flow
- `lt6911uxe_probe()` allocates state, initializes regmap/subdev, requests reset and HPD GPIOs, parses the CSI-2 endpoint, verifies the chip ID, initializes controls, creates the media entity/source pad, enables runtime PM, finalizes subdev state, requests a threaded IRQ, and registers as an async sensor subdevice.
- `lt6911uxe_fwnode_parse()` requires a CSI-2 D-PHY endpoint with exactly four data lanes and sets the output bus code to `MEDIA_BUS_FMT_UYVY8_1X16`.
- `lt6911uxe_identify_module()` enables I2C access, reads `REG_CHIP_ID`, disables I2C access, and checks for `0x2102`.
- `lt6911uxe_status_update()` reads the HDMI interrupt event. On video-ready it reads byte clock, half pixel clock, totals, active dimensions, and MIPI format, validates them, and updates `cur_mode`. On video-disappear it disables MIPI TX and clears mode dimensions. It then notifies a V4L2 source-change event.
- The threaded IRQ calls `lt6911uxe_status_update()`, locks active state, and reapplies active format so resolution changes are visible promptly.
- `enable_streams` runtime-resumes the device and writes MIPI TX enable. `disable_streams` disables TX and drops runtime PM.

## Dependencies
- Linux ACPI, GPIO descriptors, IRQ, runtime PM, regmap, and V4L2 CCI/DV timings/event/fwnode/subdevice APIs.
- ACPI match table contains `INTC10C5`; there is no OF match table in this file.
- Uses `v4l2_async_register_subdev_sensor()` to integrate into camera pipelines.

## Integration Points
- Exposes one source media pad with entity function `MEDIA_ENT_F_VID_IF_BRIDGE`.
- Emits `V4L2_EVENT_SOURCE_CHANGE` on HDMI video-ready/disappear events.
- Downstream receivers query DV timings, media-bus config, and the read-only pixel-rate control.
- Runtime PM wraps streaming and chip access after initial ACPI-powered probe.

## Risks
- Only four CSI-2 data lanes are supported; other board configurations fail probe.
- EDID support is intentionally absent because the chip’s editable EDID requires flash-like updates.
- `free_irq()` in remove uses `lt6911uxe` as the dev_id, while `request_threaded_irq()` passes the subdevice pointer; that mismatch is a local cleanup risk.
- The status-update path accepts only YUV422 8-bit MIPI format and caps fps at 60.
- Pixel-rate calculation multiplies width, height, fps, and 16 bits per pixel divided by lanes; invalid or zero mode fields can produce a zero control range until a source is detected.

## Test and Build Signals
- Build requires V4L2 CCI helpers, DV timing APIs, runtime PM, ACPI, GPIO, IRQ, and regmap.
- Runtime validation should check chip-ID read, HPD IRQ handling for video ready/disappear, source-change events, DV timings query and validation, format update, MIPI TX enable/disable, and four-lane endpoint parsing.
