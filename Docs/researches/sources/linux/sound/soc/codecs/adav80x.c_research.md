# Research: sources/linux/sound/soc/codecs/adav80x.c

## Purpose
Implements the shared ADAV801/ADAV803 ASoC codec driver, including analog/digital routing, controls, two audio interfaces, PLL/sysclk management, PCM format setup, de-emphasis, and regmap-backed component registration.

## Important APIs/Data Structures
Exports `adav80x_bus_probe()` and `adav80x_regmap_config`. `struct adav80x` stores regmap, clock source, sysclk, PLL source, per-DAI format, active sample rate, de-emphasis flag, and sysclk output power-down state. The component exposes controls for playback/capture volumes, PGA, mutes, high-pass filter, and de-emphasis.

## Control Flow
Bus probe allocates state and registers one component with two DAIs: `adav80x-hifi` and `adav80x-aux`. DAI startup enforces one sample rate across active interfaces; hw_params requires `sysclk == rate * 256`, sets ADC/DAC clocking, PCM word length, and de-emphasis. `set_sysclk()` selects internal sources or controls SYSCLK outputs and DAPM pins. `set_pll()` validates input/output frequencies, programs PLL registers, and updates PLL source routes.

## Dependencies
Depends on regmap, ASoC, PCM constraints/params, TLV controls, and local `adav80x.h`.

## Integration Points
Used by ADAV801 SPI and ADAV803 I2C wrappers. Machine drivers configure component PLL/sysclk and DAI formats, then use the HiFi and Aux DAIs.

## Risks
Only non-inverted DAI clocks are supported. HW params strictly require `rate * 256` sysclk. S/PDIF receiver is explicitly powered down because unsupported. De-emphasis register mask appears narrow and should be reviewed against hardware docs.

## Test/Build Signals
Build should export bus probe/config symbols. Runtime validation includes PLL programming for 27/54 MHz inputs, sysclk route DAPM sync, simultaneous DAI rate constraint, and supported playback/capture formats/rates.
