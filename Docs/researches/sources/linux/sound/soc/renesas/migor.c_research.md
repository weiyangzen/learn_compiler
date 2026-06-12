# Research: sources/linux/sound/soc/renesas/migor.c

## Purpose

`migor.c` is the legacy ASoC machine driver for the SH7722 Migo-R board. It connects the SIU CPU DAI to a WM8978 codec, manages an external codec-derived SIUMCKB clock, configures codec PLL/sysclk, and defines board DAPM routes.

## Important APIs/Data Structures

- `codec_freq` tracks the current codec output clock, defaulting to 8 kHz * 512.
- `siumckb_clk` and `siumckb_lookup` register a legacy clockdev clock sourced from the codec.
- `migor_hw_params()` configures the WM8978 PLL and OPCLK divider, updates the SIUMCKB clock rate, and sets the SIU external clock.
- `migor_hw_free()` disables the codec PLL when the stream use count reaches zero.
- `snd_soc_migor` defines the one-link card and DAPM widgets/routes.

## Control Flow

Module init registers the SIUMCKB clock, creates a clock lookup, allocates a `soc-audio` platform device, attaches the card as driver data, and adds the device. PCM hw_params programs codec and CPU clocks and increments a use count. Hw-free decrements the count and disables the PLL when idle. Module exit drops the lookup, unregisters the clock, and unregisters the platform device.

## Dependencies

The driver depends on SuperH legacy clock APIs, SH7722/Migo-R platform headers, SIU CPU DAI support, WM8978 codec definitions, I2C-probed codec naming, and ASoC DAPM.

## Integration Points

It is selected by `SND_SIU_MIGOR`, which also selects SIU and WM8978 support. The static DAI link connects `siu-pcm-audio` to `wm8978.0-001a`.

## Risks

This is board-specific legacy platform-device glue with hardcoded codec device name and port B assumption. `use_count` is global and must remain balanced. Clock propagation depends on legacy clockdev behavior.

## Test/Build Signals

Runtime signals include a registered `Migo-R` card, SIUMCKB rate updates to `sample_rate * 512`, WM8978 PLL disable after the last stream closes, and working headphone/onboard/external mic DAPM paths.
