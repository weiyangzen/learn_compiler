# Research: sources/linux/sound/soc/codecs/pcm512x.c

## Purpose
This file implements the shared ASoC codec driver for PCM512x-family DACs. It handles controls, DAPM, regulator and clock management, mute state, DAI constraints, PLL/divider programming, regmap paging, runtime PM, and transport-neutral probe/remove.

## Important APIs/data structures
- `struct pcm512x_priv` stores regmap, optional SCLK, supplies/notifiers, DAI format, PLL routing and coefficients, overclock limits, mute state, mutex, BCLK ratio, and TAS575x PLL forcing.
- Regulator notifier callbacks mark regcache dirty and cache-only when a supply is disabled.
- `pcm512x_controls` exposes digital/analog volume, boost, digital playback switch, de-emphasis, DSP program, automute/ramp controls, and overclock limits.
- `pcm512x_dai_ops` provides startup constraints, hw_params, DAI format, mute stream, and BCLK ratio.
- `pcm512x_set_dividers()` and PLL helpers compute SCK, PLL coefficients, DSP/DAC/NCP/OSR/BCLK/LRCLK dividers, DAC reference source, and speed mode.
- `pcm512x_regmap` defines paged virtual addressing, readable/volatile filters, defaults, and `REGCACHE_RBTREE`.
- `pcm512x_probe()`, `pcm512x_remove()`, and `pcm512x_pm_ops` are exported for I2C/SPI wrappers.

## Control flow
Probe allocates state, initializes mutex and supplies, registers regulator notifiers, enables supplies, resets the device, optionally enables SCLK, requests standby, enables runtime PM, parses OF PLL routing (`pll-in`, `pll-out`) and TAS575x naming, then registers the component and DAI. DAI startup applies different constraints for provider and consumer modes, including SCLK or BCLK-derived rate lists. `set_fmt()` programs clock output/provider bits and data format/offset. `hw_params()` writes audio word length, configures clock error detection, optionally programs/enables PLL and GPIO clock routing, calls divider computation, and halts/resumes internal clocks to synchronize. Mute updates shared mute bits under a mutex and polls analog mute detection. Runtime suspend powers down and disables supplies/SCLK; resume re-enables them, syncs regcache, and clears power-down.

## Dependencies
The driver depends on ASoC, DAPM, PCM params, TLV controls, regmap ranges/cache, regulators, regulator notifiers, clocks, runtime PM, OF parsing, math helpers, and `pcm512x.h`. I2C and SPI wrappers provide transport regmaps.

## Integration points
Machine drivers configure `pcm512x-hifi` through DAI format, optional BCLK ratio, and PCM params. Device Tree can provide `pll-in`/`pll-out` GPIO clock routing and TAS575x node names that force PLL on. Bus wrappers share the exported regmap, probe/remove, and PM ops.

## Risks
Clocking is complex and sensitive to SCLK availability, provider/consumer mode, frame size, and PLL routing. Invalid `pll-in`/`pll-out` combinations fail probe; invalid runtime ratios fail `hw_params()`. Regulator events can make regmap cache-only asynchronously, so power sequencing must be correct. Several overclock controls intentionally allow relaxed limits, increasing the need for board validation. Mute state combines user switch bits and stream mute bits, so concurrency is protected by a mutex.

## Test/build signals
Build should link both wrappers against exported symbols. Runtime signals include reset success, regulator notifier registration, standby request, correct ALSA controls, startup constraints matching provider/consumer mode, valid divider programming at common rates, PLL lock behavior when routed, mute polling completion, and successful runtime suspend/resume cache sync.
