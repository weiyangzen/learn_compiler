# Research: sources/linux/sound/soc/samsung/i2s.h

## Purpose
This public Samsung I2S header defines DAI names and clock/divider IDs used by Samsung machine drivers to configure the I2S CPU DAI.

## Important APIs/data structures
Important macros are `SAMSUNG_I2S_DAI`, `SAMSUNG_I2S_DAI_SEC`, `SAMSUNG_I2S_DIV_BCLK`, `SAMSUNG_I2S_RCLKSRC_0`, `SAMSUNG_I2S_RCLKSRC_1`, `SAMSUNG_I2S_CDCLK`, `SAMSUNG_I2S_OPCLK`, and `SAMSUNG_I2S_OPCLK_*` source selectors.

## Control flow
The header has no runtime flow. Machine drivers pass these IDs to `snd_soc_dai_set_sysclk` and `snd_soc_dai_set_clkdiv`, which are implemented by `i2s.c`.

## Dependencies
No external headers are included. The numeric constants must match the switch cases in Samsung I2S driver callbacks.

## Integration points
Board drivers such as Arndale, Midas, Snow, and Aries include this header to refer to Samsung I2S names and clock selectors without duplicating magic numbers.

## Risks
The DAI-name macros must stay in sync with the DAI driver names allocated in `i2s.c`. Clock IDs are not namespaced by type at compile time, so passing an operation-clock selector where a sysclk ID is expected would only fail or misconfigure at runtime.

## Test/build signals
Compilation of board drivers that call Samsung I2S clock APIs validates the header. Runtime validation is through machine-driver `hw_params` and late-probe clock setup succeeding on I2S-backed cards.
