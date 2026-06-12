# Research: sources/linux/drivers/media/i2c/et8ek8/et8ek8_driver.c

## Purpose
This file implements the Toshiba ET8EK8 camera sensor V4L2 subdev driver. It handles sensor power sequencing, I2C register-list programming, mode and frame-interval selection, gain/exposure/test-pattern controls, OTP/private-memory reading, sysfs exposure of that memory, stream on/off, and media entity registration.

## Important APIs/Data Structures
- `struct et8ek8_sensor` stores the V4L2 subdev, source pad, active format, reset GPIO, `vana` regulator, external clock, chip version, controls, current register list, cached private memory, power lock, and power count.
- `struct et8ek8_gain` and `et8ek8_gain_table[]` map gain control values in 0.1 EV units to analog and digital gain register values.
- Register-list helpers operate on `struct et8ek8_meta_reglist`, `struct et8ek8_reglist`, and `struct et8ek8_reg` data supplied by the companion mode table.
- I2C helpers support 8/16-bit reads and writes, buffered batches, delay entries, and register-list lookup by type.
- V4L2 controls include gain, exposure, pixel rate, and test pattern.

## Control Flow
Probe acquires reset GPIO, `vana` regulator, and external clock, initializes the power mutex, configures the V4L2 I2C subdev and one source pad, and registers the sensor subdev asynchronously. The internal `registered` callback creates the `priv_mem` sysfs file, powers the sensor, reads revision registers, imports and sorts register lists, selects the initial mode, writes power-on registers, temporarily streams to read OTP/private memory, powers off, and creates controls.

Power-on enables `vana`, enables the external clock, deasserts reset using the driver's historical polarity convention, waits for sensor cycles, writes the POWERON register list, and toggles CRC-related configuration. Power-off asserts reset, disables the clock, and disables the regulator. `et8ek8_set_power()` reference-counts users under `power_lock`.

Streaming configuration writes the current mode register list and applies saved V4L2 control values, then starts streaming by writing register `0x1252` with `0xb0`. Stream-off writes `0x30` to the same register. Format and frame-interval selection choose the closest mode from imported register lists and update exposure and pixel-rate control ranges.

OTP/private memory is read through an 8-byte windowed register interface and exposed as a binary sysfs read from `priv_mem`.

## Dependencies
- Linux I2C transfer APIs, clock, GPIO descriptor, regulator, delay, mutex, sort, module, and media bus helpers.
- V4L2 controls, device, subdev, media entity, and sensor clock helper APIs.
- Local `et8ek8_reg.h` and companion mode/register-list data provide register types, mode metadata, and `meta_reglist`.

## Integration Points
- Binds through OF compatible `toshiba,et8ek8` and I2C ID `et8ek8`.
- Registers as `MEDIA_ENT_F_CAM_SENSOR` with one source pad and a devnode.
- Camera pipelines interact through V4L2 pad format enumeration, frame-size/frame-interval enumeration, stream control, and standard controls.
- The local Kconfig and Makefile build this driver together with `et8ek8_mode.o`.
- Sysfs exposes `priv_mem` on the I2C device for OTP/private-memory consumers.

## Risks
- The reset polarity is explicitly documented as historically misinterpreted; reusing or "fixing" it without board validation can break existing hardware.
- Active-state handling is partly legacy: frame interval TRY state is not implemented, and open initializes TRY format manually.
- Register-list integrity is critical. Missing POWERON or MODE lists fail initialization, while unsupported mode data can produce invalid control ranges.
- Power is reference-counted manually; mismatched open/close or `.s_power` calls can trigger negative counts or leave hardware powered.
- OTP reads require temporary streaming during device initialization, so failures can affect probe even if normal streaming might work.

## Test/Build Signals
- Build signals include successful linkage with `et8ek8_mode.o` and local register-list symbols.
- Probe-time validation includes GPIO/regulator/clock acquisition, revision reads, register-list import, POWERON writes, OTP read attempt, stream-off, control creation, and sysfs file creation.
- Runtime validation includes media format enumeration, nearest-mode selection, frame interval switching, gain/exposure/test-pattern writes, `s_stream` operation, and suspend/resume preserving reference-counted power state.
