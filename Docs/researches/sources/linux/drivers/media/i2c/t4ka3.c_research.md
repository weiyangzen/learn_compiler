# Research: sources/linux/drivers/media/i2c/t4ka3.c

## Purpose

`t4ka3.c` is a V4L2 camera sensor subdevice driver for the Toshiba T4KA3 8 MP RAW Bayer sensor. It validates a four-lane CSI-2 firmware endpoint, exposes one source pad, manages crop/format/binning selection, controls exposure/gain/blanking/flips/test pattern/link frequency/pixel rate, programs CCI register sequences for streaming, and uses runtime PM with powerdown/reset GPIOs.

## Important APIs/Data Structures

- `struct t4ka3_data` stores the subdevice, source pad, mutex, controls, current calculated mode, device/regmap/GPIOs, streaming flag, link-frequency index, and MIPI lane count.
- `struct t4ka3_ctrls` groups the control handler plus flip, blanking, exposure, gain, test-pattern, link-frequency, and pixel-rate controls.
- `struct t4ka3_mode` stores calculated binning and post-binning crop-window offsets.
- Register constants define product ID, streaming, orientation, parameter hold, exposure, digital gains, global gain, frame length, line length, native crop/output/window registers, test pattern, and binning.
- `t4ka3_init_config`, `t4ka3_pre_mode_set_regs`, and `t4ka3_post_mode_set_regs` are CCI register sequences used during stream startup.
- `t4ka3_calc_mode()`, `t4ka3_set_pad_format()`, and selection callbacks implement crop-aware full-size or 2x binned output.

## Control Flow

Probe allocates state, validates firmware with `t4ka3_check_hwcfg()` by requiring the advertised link frequency and exactly four CSI-2 lanes, initializes the subdevice and internal state ops, acquires required powerdown and optional reset GPIOs, creates a CCI regmap, powers up and detects product ID `0x1490`, enables runtime PM, initializes the media source pad, finalizes active state, creates controls, registers the sensor subdevice asynchronously, and idles the device with autosuspend.

The initial state sets the active crop to 3280x2460 starting at top 2 and the format to 10-bit GRBG Bayer. Format setting aligns requested dimensions to even values, clamps them to the current crop, updates Bayer code according to flips, rejects active changes while streaming, recalculates binning/window offsets for active formats, resets vblank to the height-dependent default, and updates fixed hblank.

Crop selection clamps the rectangle to the native 3280x2464 array on even boundaries. If crop width/height changes, it resets the format size to the crop size. Frame-size enumeration exposes two exact sizes for the current crop: full crop and half crop.

Stream enable runtime-resumes the sensor, writes the init sequence, enables parameter hold, writes pre-mode registers, writes calculated mode/output/window/binning registers, writes post-mode registers, restores controls to hardware, releases parameter hold, and sets the stream register. Stream disable writes standby, drops the runtime PM reference, and clears `streaming`.

Controls update hardware only when the device is powered. Vblank also adjusts the exposure maximum; flips are rejected while streaming and update the reported Bayer order; exposure and gain write direct CCI registers.

## Dependencies

- Linux ACPI, I2C, GPIO, mutex, runtime PM, CCI regmap, and delay APIs.
- V4L2 async sensor registration, fwnode endpoint parsing, controls, subdevice state, stream helpers, and media entity APIs.
- Firmware endpoint with the expected link frequency and four CSI-2 data lanes.

## Integration Points

- ACPI match ID is `XMCC0003`; I2C driver name is `t4ka3`.
- Registers as `MEDIA_ENT_F_CAM_SENSOR` with a single source pad and devnode.
- Downstream CSI-2 receivers consume `MEDIA_BUS_FMT_SGRBG10_1X10` adjusted for flips, fixed pixel rate, read-only link frequency, and crop/format state.
- The driver uses `v4l2_async_register_subdev_sensor()` for camera-sensor integration.

## Risks

- Several comments note missing datasheet knowledge: link frequency is approximated, blanking limits need verification, some crop registers are guessed, and output height is programmed as `height - 2` due to suspected hardware behavior.
- `sensor->sd.state_lock` is assigned from `sensor->ctrls.handler.lock` before controls initialize `handler.lock`, which is suspicious and should be checked against subdev state locking expectations.
- `t4ka3_set_selection()` calls `t4ka3_calc_mode(sensor, format, crop)` before assigning the new crop to `*crop`, so active crop-size changes may calculate mode from the old crop.
- Stream enable uses `pm_runtime_get_sync()` and on failure jumps to `pm_runtime_put()`; this pattern can need careful PM reference handling on negative returns.
- Flip controls alter Bayer order and are blocked while streaming, so callers must renegotiate format after flips.

## Test/Build Signals

- Build should cover ACPI matching, V4L2 CCI, async sensor registration, runtime PM, GPIO descriptors, controls, and subdevice state APIs.
- Probe tests should validate endpoint parsing, link-frequency bitmap selection, four-lane rejection for other lane counts, GPIO acquisition, product-ID read, PM enable/disable cleanup, and async registration.
- Format/selection tests should cover even alignment, crop clamping, full and half frame-size enumeration, active changes while streaming, flip-dependent Bayer codes, vblank/hblank/exposure range updates, and the suspected crop recalculation ordering.
- Streaming tests should verify register sequence order, parameter hold on/off, window/binning calculations for full and half size, control restoration, stream-off PM release, and error unwinding after failed CCI writes.
