# Research: sources/linux/sound/soc/codecs/sta32x.h

## Purpose
This header defines STA32x register addresses, bit fields, and coefficient table offsets used by the STA32x ASoC driver.

## Important APIs/data structures
It defines register constants from `STA32X_CONFA` through `STA32X_FDRC2`, `STA32X_COEF_COUNT`, masks/shifts for clocking, serial audio format, protection, limiter, automode, tone, mute, and coefficient update (`CFUD`) bits. Coefficient offsets describe biquad, crossover, prescale, postscale, and mixer entries in the 62-entry coefficient RAM.

## Control flow
No executable control flow exists. `sta32x.c` uses these definitions to configure DAI parameters, expose mixer controls, program platform-data options, sync coefficient shadow RAM, and constrain regmap access.

## Dependencies
The header is self-contained apart from standard kernel preprocessing and is included by `sta32x.c`.

## Integration points
The header bridges named hardware fields to ASoC controls and DT/platform configuration in the driver. Coefficient offsets are part of the ALSA byte-control ABI because control names map to these numeric positions.

## Risks
Many masks are raw numeric constants rather than `GENMASK()`/`BIT()`, so shifts must be applied consistently by users. Coefficient offsets must remain aligned with the chip datasheet and control list; mistakes can write DSP filters to the wrong target.

## Test/build signals
Build signal is successful use by `sta32x.c`. Runtime signal is correct programming of CONFA/CONFB, limiter/tone controls, and coefficient RAM update/readback through CFUD.
