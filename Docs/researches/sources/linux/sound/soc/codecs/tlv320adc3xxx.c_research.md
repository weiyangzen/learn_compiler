# Research: sources/linux/sound/soc/codecs/tlv320adc3xxx.c

## Purpose
This file implements an ALSA SoC I2C capture codec driver for TI TLV320ADC3001/ADC3101 ADCs. It handles register paging, clock and PLL setup, capture controls, analog/digital input routing, miniDSP coefficient controls, and optional GPIO/MICBIAS pin exposure.

## Important APIs/Data Structures
- `struct adc3xxx` stores device, type, MCLK, regmap, reset GPIO, clock mode/sysclk, DT pin configuration, master/slave state, PLL route state, and a `gpio_chip`.
- `adc3xxx_regmap` defines 8-bit register/value access with regmap ranges over 128-byte pages and an RBTREE cache.
- `struct adc3xxx_rate_divs` and `adc3xxx_divs` map MCLK/rate/PLL mode to PLL P/R/J/D, NADC, MADC, and AOSR values.
- `adc3xxx_snd_controls` exposes PGA, AGC, input attenuation, ADC volume, dither, soft stepping, and miniDSP IIR coefficient controls.
- `adc3xxx_dapm_widgets` and route arrays model analog inputs, digital microphones, PGAs, ADCs, AIF output, PLL/ADC/BCLK supplies, and dynamic clock routes.
- `adc3xxx_gpio_chip` exposes GPIO1/GPIO2 and MICBIAS1/MICBIAS2 as output-capable GPIOs when configured appropriately.

## Control Flow
Probe allocates state, obtains reset GPIO and MCLK, enables MCLK, parses DT pin and MICBIAS properties, initializes regmap, resets the chip, initializes GPIO/MICBIAS state, and registers the component/DAI. `adc3xxx_set_dai_sysclk()` records sysclk and PLL mode. `adc3xxx_set_dai_fmt()` programs clock provider mode and serial format, dynamically adding or removing a BCLK DAPM route for master mode. `adc3xxx_hw_params()` selects a clock divider entry, programs word length, PLL or no-PLL clock muxing, DAPM PLL route, ADC dividers, oversampling, and BCLK divider.

## Dependencies
The driver depends on Linux I2C, clocks, GPIO descriptor/gpiolib, device tree parsing, regmap, and ASoC DAI/DAPM/control/TLV APIs. It also depends on `dt-bindings/sound/tlv320adc3xxx.h` for DT property values such as GPIO and MICBIAS modes.

## Integration Points
Device-tree compatibles and I2C IDs cover `ti,tlv320adc3001` and `ti,tlv320adc3101`. Boards must provide a reset GPIO and an MCLK because BCLK-only operation is noted as unsupported. Machine drivers connect to DAI `tlv320adc3xxx-hifi`, stream `Capture`, and route analog or digital input pins to `AIF_OUT`. GPIO consumers can request the exposed GPIO chip pins when DT configuration permits.

## Risks
- MCLK is mandatory even though hardware can use BCLK; unsupported clock topologies fail probe.
- Dynamic DAPM routes for PLL and master BCLK must stay synchronized with runtime format/clock choices.
- GPIO input mode is warned as not implemented; only output behavior is supported.
- MiniDSP coefficient controls write raw 16-bit coefficient words, so invalid user values can alter filter behavior directly.
- Some control comments document empirical quirks in AGC and fine volume behavior.

## Test/Build Signals
Build with I2C, regmap, clk, gpiolib, OF, and ASoC. Runtime tests should cover supported MCLK/rate pairs, PLL auto/enable/bypass modes, master and slave DAI formats, 16/20/24/32-bit capture, DAPM routes for analog and digital mics, GPIO/MICBIAS output operation, and coefficient read/write round trips.
