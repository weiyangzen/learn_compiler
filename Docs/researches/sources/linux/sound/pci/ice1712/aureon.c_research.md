# Research: sources/linux/sound/pci/ice1712/aureon.c

## Purpose

This file provides ICE1724 low-level board support for Terratec Aureon 5.1 Sky, Aureon 7.1 Space, Aureon 7.1 Universe, and AudioTrak Prodigy 7.1 variants. It initializes WM8770/WM-family analog codecs, STAC9744 AC97-compatible routing through GPIO/Xilinx logic, CS8415A S/PDIF receiver controls, optional PCA9554 input selection for Aureon Universe, headphone amplifier GPIO, mixer controls, EEPROM templates, and card-info entries.

## Important APIs/Data Structures

- `struct aureon_spec` is board-private state stored in `ice->spec`. It caches STAC9744 register values, CS8415 input mux selection, master and per-DAC WM attenuation/mute state, and PCA9554 output state.
- WM8770 register constants (`WM_DAC_ATTEN`, `WM_ADC_GAIN`, `WM_ADC_MUX`, `WM_MASTER`, and others) define the codec register interface.
- CS8415 constants identify S/PDIF receiver control, Q-subcode, rate, channel-status, and ID registers.
- PCA9554 constants define the I2C GPIO expander registers used by Aureon Universe.
- GPIO/SPI helpers include `aureon_spi_write()`, `aureon_spi_read()`, `wm_get()`, `wm_put()`, `aureon_cs8415_get/read/put()`, `aureon_ac97_write/read()`, and `aureon_pca9554_write()`.
- Mixer control arrays are grouped as `aureon_dac_controls`, `wm_controls`, `ac97_controls`, `universe_ac97_controls`, and `cs8415_controls`.
- EEPROM template arrays define synthetic EEPROM contents for each board variant.

## Control Flow

The ICE1724 core matches a `snd_vt1724_aureon_cards[]` entry and calls `aureon_init()`. This allocates `struct aureon_spec`, sets DAC/ADC counts based on the subvendor, allocates one `snd_akm4xxx` object as an image cache for WM register values, calls `aureon_reset()`, initializes cached master/per-DAC volumes as muted, writes those mute states to the WM codec, and installs a PM resume callback when enabled.

`aureon_reset()` first initializes the STAC9744 cache and AC97 master state, configures GPIO direction, resets the WM codec through GPIO, writes the board-specific WM initialization table, initializes CS8415A for boards that have it, enables the headphone amplifier, restores GPIO state, and initializes PCA9554 direction/output defaults.

Control construction in `aureon_add_controls()` always adds DAC and WM controls, conditionally adds Universe-specific or generic AC97 controls, and probes CS8415 ID before adding S/PDIF receiver controls. The 5.1 card skips the side-channel DAC controls by reducing the DAC-control count.

Mixer put paths generally save GPIO state, update cached control values, write through SPI/GPIO/I2C, and restore GPIO state. WM master/per-channel volume controls combine master attenuation, per-DAC attenuation, and mute bits before writing the final codec attenuation registers.

Resume calls `aureon_reset()` and then reapplies stored volume values to work around stale post-resume WM state.

## Dependencies

The file depends on Linux delay, interrupt, init, slab, and mutex APIs; ALSA core and TLV APIs; and local `ice1712.h`, `envy24ht.h`, and `aureon.h`. It relies on ICE1712 GPIO helpers, the ICE1724 core's `struct snd_ice1712`, AC97 register constants, ALSA control APIs, and optional PM sleep configuration.

## Integration Points

- `snd_vt1724_aureon_cards[]` is the board-info table consumed by ICE1724 card matching.
- Synthetic EEPROM arrays integrate boards that do not provide complete EEPROM data.
- GPIO bit definitions from `aureon.h` are used for SPI, AC97/Xilinx, headphone amp, and Prodigy LT/XT variants.
- ALSA mixer controls expose WM playback/capture, AC97 input playback, CS8415 S/PDIF capture metadata, headphone amp, deemphasis, oversampling, and Universe aux source controls.
- PM integration is through `ice->pm_resume` and `ice->pm_suspend_enabled`.

## Risks

- Several hardware protocols are bit-banged over shared GPIO lines. Missing `save_gpio_status()`/`restore_gpio_status()` or wrong mask setup could interfere with other ICE1724 GPIO users.
- STAC9744 reads are cache-only; if hardware changes state outside this driver, ALSA control reads will not observe it.
- `aureon_get_headphone_amp()` reads `AUREON_HP_SEL` even though LT/XT write paths use `PRODIGY_HP_SEL`, so Prodigy LT/XT reporting may not mirror the write bit.
- CS8415 controls are skipped when ID does not match `0x41`, so boards with absent or unreadable S/PDIF receiver get fewer controls by design.
- The file uses `ice->akm[0].images` as a WM register cache despite comments noting it is a reuse of AKM infrastructure, so assumptions about AKM image layout matter.

## Test/Build Signals

- Build signal is successful linkage of `aureon.o` into `snd-ice1724.o` and resolution of `snd_vt1724_aureon_cards`.
- Runtime tests should cover each subvendor path: 5.1 control count, 7.1 side controls, Universe PCA9554 aux source, Prodigy-specific WM init, and LT/XT GPIO pin mapping.
- Mixer tests should verify master/per-channel mute and volume interactions, PCM digital volume latch/update, ADC source selection, S/PDIF receiver rate/status reads, headphone amp toggling, deemphasis, and oversampling.
- PM testing should suspend/resume and confirm `aureon_reset()` plus cached volume restoration leaves ALSA controls and audio output coherent.
