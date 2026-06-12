# Research: sources/linux/drivers/pwm/pwm-crc.c

## Purpose
`pwm-crc.c` drives the Intel Crystal Cove PMIC PWM, mainly for backlight control, through the parent PMIC regmap.

## Important APIs/Data Structures
- `struct crystalcove_pwm` stores the parent regmap.
- `crc_pwm_calc_clk_div()` converts a requested period to the PMIC clock divider register value.
- `crc_pwm_apply()` writes duty, divider, output-enable, and backlight-enable registers.
- `crc_pwm_get_state()` reads divider and duty registers back into PWM state.

## Control Flow
Probe obtains the parent `intel_soc_pmic`, allocates one PWM, stores the PMIC regmap, installs ops, and registers the chip. Apply rejects periods above `PWM_MAX_PERIOD_NS` and inverted polarity. It disables backlight before turning off, updates duty when duty/period changed, clears output enable before changing divider while running, writes the divider plus enable bit, and enables backlight after turning on.

## Dependencies
The driver depends on Intel SoC PMIC MFD data, regmap, platform child devices, and the PWM framework.

## Integration Points
It registers as platform driver `crystal_cove_pwm` and exposes one PWM channel sourced by the Crystal Cove PMIC. It interacts with both PWM output enable and a separate `BACKLIGHT_EN` register.

## Risks
Only normal polarity is supported. Period is bounded by the PMIC divider range. Apply decisions compare against the PWM core's cached state, so correct core state updates matter. Backlight enable sequencing is required to avoid inconsistent output.

## Test/Build Signals
Build requires `CONFIG_PWM_CRC` and `INTEL_SOC_PMIC`. Runtime tests should cover enable and disable sequencing, period changes while enabled, maximum period rejection, duty scaling to 0-255, and `get_state()` recovery from PMIC registers.
