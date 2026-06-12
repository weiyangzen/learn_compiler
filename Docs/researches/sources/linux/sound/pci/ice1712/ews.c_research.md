# Research: sources/linux/sound/pci/ice1712/ews.c

## Purpose
`ews.c` implements Terratec and terrasoniq board support for EWX24/96, EWS88MT/D, DMX 6Fire, Phase 88, and TS88 ICE1712 cards. It provides GPIO-bit-banged I2C, external PCF expander handling, AK4524 codec selection, CS8404/CS8427 S/PDIF support, and card-specific mixer controls.

## Important APIs/Data Structures
- `struct ews_spec` stores up to three `snd_i2c_device` pointers for board-specific external chips.
- `snd_ice1712_ewx_cs8427_bit_ops` defines bit-level I2C operations over ICE1712 GPIO pins, including start/stop, direction changes, line writes, and data reads.
- AKM templates (`akm_ews88mt`, `akm_ewx2496`, `akm_6fire`) define ADC/DAC counts, AK4524 type, and board-specific lock callbacks.
- S/PDIF callback set (`ews88_*`) adapts CS8404 status-bit encode/decode and stream/default controls to `ice->spdif.ops`.
- Control tables expose EWX input/output sensitivity, EWS88MT per-channel input sensitivity and output sensitivity, EWS88D ADAT/S/PDIF toggles, and DMX 6Fire input/feature controls.
- `snd_ice1712_ews_cards[]` is the exported card-info table.

## Control Flow
`snd_ice1712_ews_init` first assigns analog channel counts by subvendor, allocates `ews_spec`, creates the GPIO-backed ALSA I2C bus, and registers external I2C devices depending on the board. EWS88MT-like cards create CS8404 plus two PCF8574 devices and validate the front module by selecting no AK4524 chip. EWS88D creates a PCF8575 device. DMX 6Fire creates a PCF9554 and initializes its config register.

S/PDIF setup then branches by board. EWX24/96 and DMX 6Fire initialize CS8427 with different addresses and set the receiver error mask. EWS88MT/D-style boards install CS8404 callbacks and write default status bits. Analog-capable boards allocate `ice->akm` and initialize AK4524 access through the appropriate GPIO/PCF chip-select callback.

`snd_ice1712_ews_add_controls` builds core S/PDIF controls only for non-CS8427 boards, then AKM controls where analog codecs exist, then card-specific mixer controls.

## Dependencies
- Depends on `ice1712.h` for core GPIO, AKM, S/PDIF, I2C, and control helpers.
- Depends on `ews.h` for subvendor IDs, GPIO masks, and external chip addresses.
- Uses ALSA CS8427 and CS8404 helpers for S/PDIF transceiver/control encoding.
- Uses PCF8574/PCF8575/PCF9554 devices as generic I2C byte targets through ALSA I2C APIs.

## Integration Points
- Exported `snd_ice1712_ews_cards[]` is included in the core `card_tables[]` lookup.
- The file fills `ice->spec`, `ice->i2c`, `ice->cs8427`, `ice->spdif.ops`, `ice->akm`, `ice->num_total_dacs`, and `ice->num_total_adcs`.
- EWS I2C start/stop saves and restores shared GPIO direction/mask through core helpers, allowing bit-banged I2C and AKM serial access to coexist.
- `snd_ice1712_ews_add_controls` is invoked after the core mixer/control setup in `ice1712.c`.

## Risks
- `snd_ice1712_ews88d_control_put` computes `ndata` for one byte but sends `data` rather than `ndata`, which looks suspicious and may prevent EWS88D control writes from taking effect.
- I2C and AKM access share GPIO pins; missing restore paths or failed transactions can leave GPIO direction/mask in a bad state.
- Front-module absence on EWS88MT is detected as an I2C chip-select error and aborts init, so cabling issues become probe failures.
- Several controls invert hardware polarity; mixer regressions can present reversed user-visible semantics.
- DMX 6Fire PCA writes in control paths do not always propagate write errors back after a changed value is detected.

## Test/Build Signals
- Build signal is successful compilation with ALSA I2C, CS8427, CS8404, and AKM support.
- Probe signals include successful creation of expected I2C devices per subvendor and CS8427/CS8404 initialization.
- Mixer signals include EWX sensitivity controls, EWS88MT eight input sensitivity elements, EWS88D ADAT controls, and DMX 6Fire analog input select appearing only on matching models.
- Runtime tests should exercise GPIO/I2C reads and writes under mixer control changes, S/PDIF rate changes at 32/44.1/48 kHz, and AK4524 chip selection for each analog codec.
