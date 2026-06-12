# Research: sources/linux/sound/soc/codecs/sta32x.c

## Purpose
This file implements the ASoC I2C driver for ST STA32x/STA326-family 2.1-channel digital audio amplifiers, including volume/tone/limiter controls, coefficient RAM access, MCLK-based stream setup, regulator/GPIO power sequencing, and optional ESD watchdog recovery.

## Important APIs/data structures
`struct sta32x_priv` holds regmap, optional `xti` clock, regulators, platform data, MCLK/format, coefficient shadow RAM, watchdog work, reset GPIO, and coefficient mutex. ALSA byte controls expose 24-bit biquad/mixer/prescale coefficients. Regmap tables restrict readable/writable/volatile ranges.

## Control flow
I2C probe parses platform/DT data, obtains clock/GPIO/regulators, initializes regmap, and registers ASoC. Component probe enables clock/supplies, performs reset, applies platform-data bit settings, initializes coefficient shadow defaults, starts optional watchdog infrastructure, forces STANDBY, and disables the extra supply enable. `set_sysclk` records MCLK. `hw_params` computes interpolation ratio and MCLK/sample-rate ratio, validates data width/format, and programs CONFA/CONFB. Bias transitions enable supplies, reset, sync coefficient shadow/regcache, start/stop watchdog, and power down/up the amplifier bits.

## Dependencies
It depends on I2C, regmap, regulators, optional clock and reset GPIO, workqueues, ASoC, PCM params, DT parsing, and `sta32x.h` plus `<sound/sta32x.h>` platform data.

## Integration points
I2C IDs are `sta326`, `sta328`, `sta329`; OF compatible is `st,sta32x`. Machine drivers must configure MCLK before `hw_params` and route the `"sta32x-hifi"` playback DAI to LEFT/RIGHT/SUB outputs.

## Risks
`hw_params` fails if MCLK was not set or ratio is unsupported. Coefficient access must preserve CFUD reserved bits and stay serialized; put lacks explicit mutex unlike get. Optional ESD watchdog compares live vs cached CONFA and resyncs after reset, but only if DT/platform data enables it. Platform data is required; without DT or platdata, component probe dereferences `pdata`.

## Test/build signals
Build signal includes regmap MAPLE cache, coefficient byte controls, and DT parsing. Runtime tests should cover supported MCLK ratios, all formats/widths, regulator/reset sequencing, coefficient get/put/sync, watchdog resync, and DT property mapping.
