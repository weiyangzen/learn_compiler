# Research: sources/linux/sound/ppc/daca.c

## Purpose
This file implements PowerMac DACA codec mixer support over Keywest I2C. It initializes the DAC, exposes deemphasis, master playback volume, and power amplifier controls, and restores codec state after resume.

## Important APIs/Data Structures
- `struct pmac_daca` contains a `struct pmac_keywest` I2C descriptor plus cached left/right volume, deemphasis, and amplifier state.
- `snd_pmac_daca_init()` allocates mixer state, initializes Keywest I2C, and registers ALSA controls.
- `daca_init_client()` writes initial sample-rate/configuration and zero volume to DACA registers.
- `daca_set_volume()` writes two-byte volume/deemphasis data to `DACA_REG_AVOL`.
- `daca_cleanup()` unregisters I2C resources and frees mixer data.

## Control Flow
Initialization requests the `i2c-powermac` module, allocates `pmac_daca`, sets amplifier default on, fills Keywest address/client callbacks, and calls `snd_pmac_keywest_init()`. If I2C binding succeeds, it sets the card mixer name and registers three controls. Put callbacks update cached state and write the DACA register only when values change. Resume rewrites sample-rate, amplifier config, and volume/deemphasis state.

## Dependencies
The file depends on Linux I2C SMBus helpers, module auto-loading, ALSA controls, common PMAC structures, and the Keywest helper functions in `keywest.c`.

## Integration Points
`powermac.c` calls `snd_pmac_daca_init()` for `PMAC_DACA`. `pmac.c` uses `chip->mixer_free` during cleanup and `chip->resume` during resume. The DACA model disables capture in `snd_pmac_detect()`, so this mixer pairs with playback-only PCM.

## Risks
I2C setup can return probe deferral or device-not-found errors; initialization must unwind through card free. `daca_set_volume()` requires a valid client and logs failures, but control cache may already have changed. Volume range is limited to `0x38`; user inputs beyond that are rejected in the ALSA put path.

## Test/Build Signals
Build requires I2C and PowerMac support. Runtime signals include successful Keywest client binding at address `0x4d`, mixer name `PowerMac DACA`, working amplifier mute/unmute, volume writes reflected audibly, and codec state restored after suspend/resume.
