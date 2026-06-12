# Research: sources/linux/drivers/pwm/pwm-img.c

## Purpose
Imagination Technologies PWM DAC driver for Pistachio-style hardware. It manages four PWM outputs with shared control registers, per-channel timebase/duty registers, syscon integration, and runtime/system PM.

## Important APIs/Data Structures
- `struct img_pwm_chip` stores MMIO base, peripheral syscon regmap, two clocks, SoC data, min/max period, and suspend register snapshots.
- `struct img_pwm_soc_data` supplies maximum timebase range.
- `img_pwm_config()`, `img_pwm_enable()`, `img_pwm_disable()`, and `img_pwm_apply()` implement PWM state transitions.
- PM hooks provide runtime clock gating and system suspend register save/restore.

## Control Flow
Probe maps registers, looks up the `img,cr-periph` syscon, gets `sys` and `pwm` clocks, enables runtime PM, calculates min/max period from clock rate and hardware limits, then adds the chip. Apply rejects unsupported polarity and out-of-range periods, resumes the device, configures the channel if enabled, and autosuspends. Enable clears the channel's PDM bit in peripheral registers and sets the PWM channel enable; disable clears enable and sets the PDM bit. System suspend forces runtime resume if needed, snapshots registers, and suspends clocks; resume restores channel/control registers and peripheral PDM state.

## Dependencies
Depends on OF matching, syscon/regmap, runtime PM, two named clocks, and platform MMIO resources.

## Integration Points
Matches Imagination/Pistachio OF data and registers as `img-pwm`. The peripheral syscon is an integration point outside the PWM block because output routing is controlled via `PERIP_PWM_PDM_CONTROL`.

## Risks
Only normal polarity is supported. Runtime PM ordering is important because register access requires clocks. Period range is derived once from clock rate; dynamic clock changes are not handled. Resume must synchronize both PWM registers and syscon output bits or channels may remain routed incorrectly.

## Test/Build Signals
Build with PWM, PM runtime, clk, and syscon enabled. Runtime tests should cover period bounds, autosuspend paths, syscon lookup failure, suspend/resume with enabled channels, and clock-rate-zero probe failure.
