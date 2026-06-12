# Research: sources/linux/sound/pci/ice1712/delta.c

## Purpose
`delta.c` provides the ICE1712 board-support layer for M-Audio Delta-family cards, Audiophile 24/96, Delta 410/1010/1010LT/44/66 variants, Digigram VX442, Lionstracs Mediastation, and Edirol DA2496. It translates those boards' GPIO wiring into codec selection, S/PDIF transceiver access, sample-rate side effects, power-management restore behavior, and ALSA mixer controls.

## Important APIs/Data Structures
- `snd_ice1712_delta_cards[]` is the card-info export consumed by the core driver. Each entry maps a subvendor ID to a model string, display name, `snd_ice1712_delta_init`, optional `no_mpu401`, and `snd_ice1712_delta_add_controls`.
- `ap_cs8427_i2c_ops` implements a GPIO/SPI-backed `snd_i2c_ops` adapter for CS8427 devices on Audiophile, Delta 410, Delta 1010E/LT, Delta 66E, and VX442.
- `akm_*` and `akm_*_priv` templates describe AK4524, AK4528, and AK4529 codec topology, serial data/clock pins, chip-select addressing, and rate callbacks for each board family.
- S/PDIF callbacks (`delta_open_spdif`, `delta_setup_spdif`, default/stream get-put helpers) populate `ice->spdif.ops` for CS8403-based boards.
- GPIO controls created with `ICE1712_GPIO` expose word-clock selection/status, Delta DiO optical input selection, and S/PDIF input status.

## Control Flow
Initialization starts in `snd_ice1712_delta_init`. It normalizes some subvendor IDs based on EEPROM GPIO direction, assigns `num_total_dacs` and `num_total_adcs`, installs suspend/resume callbacks when enabled, initializes the SPI clock GPIO, then branches by subvendor for S/PDIF setup. CS8427-based boards create an ALSA I2C bus with `ap_cs8427_i2c_ops` and call `snd_ice1712_init_cs8427`; older Delta 66/DiO boards install CS8403 S/PDIF callbacks and write default status bits; Delta 1010-like boards attach GPIO rate callbacks for DFS handling.

Analog initialization is skipped for boards without local AKM analog setup, otherwise an `snd_akm4xxx` object is allocated and initialized with the board-specific template. Rate changes later flow from the core `snd_ice1712_set_pro_rate` path into either `delta_1010_set_rate_val`, `delta_ak4524_set_rate_val`, or `vx442_ak4524_set_rate_val`. The AKM rate path may reset codecs around DFS changes to avoid unstable high-rate configuration.

Control construction in `snd_ice1712_delta_add_controls` adds board-specific word-clock or optical-input controls first, core S/PDIF controls for CS8403 boards, volatile S/PDIF input status where supported, then AKM codec controls for analog-capable variants.

## Dependencies
- Depends on core ICE1712 state and helpers from `ice1712.h`, especially GPIO access, S/PDIF control building, CS8427 initialization, and AKM initialization.
- Uses ALSA I2C and codec helpers from `<sound/cs8427.h>`, `<sound/cs8403.h>`, and AKM support exposed through the core header.
- Relies on GPIO bit definitions and subvendor IDs from `delta.h`.
- Uses kernel locking helpers (`guard(mutex)`, `scoped_guard(spinlock_irq*)`) around GPIO and S/PDIF state.

## Integration Points
- Exported card table is included by `ice1712.c` through `delta.h` and participates in the core `card_tables[]` probe lookup.
- `chip_init` mutates `ice->num_total_dacs`, `ice->num_total_adcs`, `ice->gpio.set_pro_rate`, `ice->spdif.ops`, `ice->i2c`, `ice->cs8427`, and `ice->akm`.
- `build_controls` must run after the core professional PCM has been created, because `snd_ice1712_spdif_build_controls` expects `ice->pcm_pro`.
- CS8427 boards reuse the core CS8427 IEC958 build path in `ice1712.c`; CS8403 boards provide their own status-bit encode/decode callbacks.
- PM callbacks restore CS8427 or CS8403 S/PDIF state and reinitialize AKM codec images/volumes.

## Risks
- GPIO bit banging is timing-sensitive and board-specific; wrong chip-select polarity or stale GPIO state can select the wrong codec or S/PDIF chip.
- `delta_ak4524_set_rate_val` resets codecs when DFS changes, so rate transitions can create audible artifacts if sequencing regresses.
- Several boards are distinguished by EEPROM GPIO direction rather than only subvendor ID; changing normalization can misclassify revised hardware.
- Delta1010LT word-clock status reads a CS8427 receiver error register through the emulated I2C path; I/O errors are logged but the read value is still used.
- Analog initialization allocates `ice->akm`; failures after partial S/PDIF setup must be propagated cleanly to probe failure.

## Test/Build Signals
- Build coverage should compile this file with the ICE1712 ALSA PCI driver and headers that provide CS8403/CS8427 and AKM helpers.
- Probe-time signals include successful card matching through `snd_ice1712_delta_cards[]`, successful I2C bus creation for CS8427 variants, and AKM control creation for analog variants.
- Runtime signals include ALSA mixer controls for word clock, S/PDIF status, IEC958 controls, and AKM volumes appearing only on the appropriate models.
- Rate-change testing should exercise 44.1/48 kHz and >48 kHz transitions to verify DFS GPIO behavior and VX442 codec register updates.
- Suspend/resume testing should confirm S/PDIF and AKM codec state restoration on PM-enabled builds.
