# Research: sources/linux/sound/soc/fsl/lpc3xxx-i2s.c

## Purpose
`lpc3xxx-i2s.c` is the ASoC CPU DAI driver for LPC32xx/LPC3xxx I2S controllers. It manages clock enablement, stream exclusivity, register programming through regmap, DMA data setup, and PCM component registration.

## Important APIs/Data Structures
- `__lpc3xxx_find_clkdiv()` searches 8-bit divider pairs to approximate the requested bit clock.
- DAI ops implement startup, shutdown, trigger, hw_params, set_sysclk, set_fmt, and DAI probe.
- `lpc3xxx_i2s_dai_driver` advertises 1-2 channels, selected rates, S8/S16_LE/S32_LE formats, and symmetric stream parameters.
- `lpc32xx_i2s_probe()` maps MMIO, creates regmap, gets clock rate, registers component/DAI, initializes DMA FIFO addresses, and calls `lpc3xxx_pcm_register()`.

## Control Flow
Startup serializes with a mutex, rejects duplicate playback/capture opens, and enables the controller clock when the first stream starts. `set_sysclk()` records the desired audio rate for later divider calculation, and `set_fmt()` accepts only I2S with CPU bit/frame provider. `hw_params()` builds DAO/DAI control bits from sample width/channels, calculates dividers, writes DMA request configuration and TX/RX rate registers, then programs the stream control register. Trigger clears or sets STOP/RESET bits. Shutdown stops the stream, clears rate registers, and disables the clock when no streams remain.

## Dependencies
- Depends on `lpc3xxx-i2s.h`, regmap MMIO, clocks, DMAengine PCM, and platform OF compatible `"nxp,lpc3220-i2s"`.
- Relies on `lpc3xxx_pcm_register()` from `lpc3xxx-pcm.c`.

## Integration Points
- Provides CPU DAI and DMA addresses for machine drivers using LPC32xx I2S.
- Registers a PCM platform using the companion LPC3xxx DMAengine PCM implementation.

## Risks
- Divider search is brute-force and approximates based on scaled integer math; odd rates may have clock error.
- Only I2S master/provider mode is accepted by `set_fmt()`.
- Stream state is tracked by flags, so cleanup after failed mid-stream setup must preserve `streams_in_use`.

## Test/Build Signals
- Build requires LPC32xx clock/regmap support and `lpc3xxx-pcm.c`.
- Runtime signals include successful DAI registration, clock enable/disable balance, and playback/capture with correct divider programming.
- Tests should cover each supported sample width, mono/stereo, busy-open rejection, trigger transitions, and invalid DAI formats.
