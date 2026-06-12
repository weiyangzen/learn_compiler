# Research: sources/linux/drivers/hwmon/as370-hwmon.c

## Purpose
- Implements a minimal platform hwmon driver for the Synaptics AS370 SoC PVT temperature monitor.
- Exposes a single temperature input derived from memory-mapped status register bits.
- Initializes the PVT block into temperature-sensing mode during probe.

## Important APIs/Data Structures
- `struct as370_hwmon` stores the mapped register base.
- Register macros define `CTRL`, `STS`, power-down/enable bits, temperature/voltage select bits, device select bits, `BN_MASK`, and end-of-conversion bit.
- `init_pvt()` programs the control register through power-down, temperature select, enable, and power-up steps.
- `as370_hwmon_read()` reads `STS`, extracts the raw 12-bit code, and converts it to millidegrees with `DIV_ROUND_CLOSEST(val * 251802, 4096) - 85525`.
- `as370_hwmon_is_visible()` exposes only `temp1_input`.

## Control Flow
- The platform driver binds to device tree compatible `syna,as370-hwmon`.
- Probe allocates `struct as370_hwmon`, maps the first platform resource, initializes the PVT block, and registers a hwmon device named `as370`.
- Runtime hwmon reads call the single read callback and return converted temperature for `hwmon_temp_input`.

## Dependencies
- Depends on platform-device probing, device tree matching, devm MMIO resource mapping, relaxed MMIO read/write helpers, bitfield macros, and hwmon info-channel registration.
- There are no clocks, resets, interrupts, or calibration tables handled in this file.

## Integration Points
- Integrates with the hwmon subsystem through `devm_hwmon_device_register_with_info()`.
- Integrates with AS370 device tree by consuming one MMIO resource from the matched platform device.
- The exported attribute is standard hwmon `temp1_input`, so generic monitoring tools can consume it.

## Risks
- The read path ignores the `EOC` bit, so it assumes the status register always contains a valid conversion after initialization.
- Initialization uses a fixed sequence and does not preserve existing control bits beyond those it writes.
- Temperature conversion constants are SoC-specific and have no local calibration validation.
- Lack of clock/reset management means this depends on firmware or parent drivers leaving the block accessible.

## Test/Build Signals
- Build validates platform, OF, MMIO, and hwmon API use.
- Runtime signals include successful bind on `syna,as370-hwmon`, readable `temp1_input`, and plausible millidegree values across temperature changes.
- Hardware validation should check whether `EOC` handling is needed for transient reads.
