# Research: sources/linux/drivers/media/i2c/og01a1b.c

## Purpose
`og01a1b.c` is a modern V4L2 CCI I2C sensor driver for the OmniVision OG01A1B. It supports a single 1280x1024 120 FPS mode over two-lane CSI-2, 8-bit or 10-bit monochrome output, runtime PM, optional regulators and reset GPIO, link-frequency validation, exposure/gain/blanking controls, and stream enable/disable through pad stream operations.

## Important APIs and Data Structures
- `struct og01a1b` stores device resources, CCI regmap, xvclk, reset GPIO, optional regulators, V4L2 subdev/media pad/control handler, key controls, current mode, and selected media bus code.
- `struct og01a1b_mode` describes mode dimensions, HTS/VTS timing, link-frequency index, and register-list pointer.
- `struct og01a1b_link_freq_config` and `struct og01a1b_reg_list` wrap PLL/data-rate and mode register tables.
- `og01a1b_mbus_formats[]` supports `MEDIA_BUS_FMT_Y10_1X10` and `MEDIA_BUS_FMT_Y8_1X8`.
- Controls are created in `og01a1b_init_controls()` and include read-only link frequency, pixel rate, read-only hblank, vblank, analogue gain, digital gain, exposure, and test pattern.

## Control Flow
Probe initializes the subdevice and CCI regmap, gets and validates the 19.2 MHz external clock, validates CSI-2 firmware configuration, acquires optional reset and regulators, powers on the sensor to read the chip ID, initializes default mode/code and controls, sets up media entity/state, registers as an async sensor subdevice, then enables runtime PM and idles the device.

`og01a1b_check_hwcfg()` requires a firmware graph endpoint with CSI-2 D-PHY, exactly two data lanes, and link frequencies containing the supported 500 MHz entry. Power-on enables optional regulators in AVDD/DOVDD/DVDD order, enables the clock, deasserts reset, and waits for the required startup delay. Power-off waits, disables the clock, asserts reset, and disables regulators in reverse order.

Streaming uses the pad `.enable_streams`/`.disable_streams` API. Enable resumes runtime PM, writes link-frequency PLL registers, writes the current mode register table, programs output bit depth, applies controls, and writes mode-select streaming. Disable writes standby and releases runtime PM autosuspend.

Format setting chooses the nearest supported mode, updates pad format dimensions, and for active formats updates link frequency, pixel rate, vblank/exposure limits, hblank, current mode, and selected bus code. Init-state seeds try state from the current mode/code.

## Dependencies
- Kernel subsystems: I2C, V4L2 CCI helpers, V4L2 subdev/control/device/fwnode APIs, media controller, runtime PM, clocks, GPIO descriptors, optional regulators, ACPI/OF match tables.
- The source uses V4L2 CCI I2C helpers and declares an I2C driver named `og01a1b`.

## Integration Points
- OF compatible is `ovti,og01a1b`; ACPI ID is `OVTI01AC`.
- Firmware endpoint must describe two CSI-2 data lanes and supported `link-frequencies`.
- Optional supplies are named `avdd`, `dovdd`, and `dvdd`; reset GPIO is optional; xvclk must run at 19.2 MHz.
- User space configures the sensor through one source pad, pad streams, and standard V4L2 controls.

## Risks
- `og01a1b_set_format()` does not clamp unsupported requested media bus codes before using them to choose bits per pixel; unsupported codes can be stored in pad state unless callers enumerate correctly.
- Remove disables runtime PM but does not explicitly force power-off if the device is still active.
- Only one mode is supported; any board expecting alternate frame rates/resolutions requires new timing tables and control-range updates.
- Optional regulators mean some board power errors may be deferred to hardware behavior if supplies are not modeled.
- The mode table is large and opaque; register-list regressions require hardware validation.

## Test/Build Signals
- Compile coverage should include the V4L2 CCI helper path, ACPI/OF match declarations, and I2C driver path named `og01a1b`.
- Hardware tests should verify OF and ACPI probe paths, clock-rate rejection, CSI-2 lane/link-frequency validation, chip-ID read (`0x470141`), runtime suspend/resume, stream enable/disable, 8-bit and 10-bit output format selection, exposure/vblank range coupling, analogue/digital gain writes, and test patterns.
- Useful failure signals include `failed to init CCI`, unsupported external clock, missing link frequencies, CSI-2 lane mismatch, chip ID mismatch, and register-list write failures during stream enable.
