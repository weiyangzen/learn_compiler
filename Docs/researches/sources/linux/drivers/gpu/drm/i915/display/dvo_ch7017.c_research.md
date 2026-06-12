# Research: sources/linux/drivers/gpu/drm/i915/display/dvo_ch7017.c

## Purpose
- Implements the i915 DVO adapter operations for Chrontel CH7017/CH7018/CH7019 LVDS/TV encoder chips.
- Provides I2C probing, mode validation, LVDS mode programming, DPMS, hardware-state query, register dumping, and cleanup.

## Important APIs/Data Structures
- Register macros define CH7017 TV, clock, GPIO, power, version/device ID, LVDS scaler, PLL, power sequencing, output enable, and control registers.
- `struct ch7017_priv` is minimal private state attached to `intel_dvo_device`.
- I2C helpers `ch7017_read()` and `ch7017_write()` perform register access through `dvo->i2c_bus` and `dvo->target_addr`.
- `ch7017_ops` exports the `intel_dvo_dev_ops` callbacks used by the i915 DVO core.

## Control Flow
- Init allocates private state, attaches the I2C adapter, reads the device ID, accepts CH7017/18/19 IDs, and logs the detected chip.
- Mode validation rejects pixel clocks above 160 MHz.
- Mode set dumps registers, chooses LVDS PLL/output settings based on the requested clock, encodes active dimensions, powers LVDS down, writes PLL/scaler/output registers, and powers LVDS back up.
- DPMS always powers down TV/DAC paths and toggles the LVDS power-down bit, then waits 20 ms.
- Hardware-state reads the LVDS power-down register; destroy frees private state.

## Dependencies
- Depends on i915 DVO core types from `intel_display_types.h` and `intel_dvo_dev.h`, DRM debug logging, I2C transfer APIs, and display mode flags.
- Built into i915 through the output/encoder object list in the i915 Makefile.

## Integration Points
- The i915 DVO framework calls `ch7017_ops` for older platforms with this external encoder.
- Register programming configures the external Chrontel chip rather than i915 MMIO directly.

## Risks
- Dual-channel panel detection is hardcoded with an `if (1)` assumption.
- Register programming is based on old datasheet magic values and limited clock thresholds.
- The detect callback always reports connected, so nonexistent or disconnected panels may still appear once the chip probes.
- I2C failures in mode set are not propagated because writes return bool but the mode-set path ignores failures.

## Test/Build Signals
- Build verifies DVO ops and I2C helper API compatibility.
- Runtime validation requires hardware with CH7017/18/19, successful I2C ID reads, LVDS mode set below 160 MHz, DPMS toggles, and useful register dumps under DRM debug.
