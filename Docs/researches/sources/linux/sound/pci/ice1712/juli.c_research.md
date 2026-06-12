# Research: sources/linux/sound/pci/ice1712/juli.c

## Purpose
This file provides the ESI Juli@ board support layer for the common VT1724 driver. It programs the board-specific Xilinx/PLL clocking GPIOs, AK4358 DAC, AK5385 ADC GPIO mode bits, AK4114 S/PDIF receiver, monitoring switches, virtual master volume, S/PDIF input rate handling, and EEPROM override data.

## Important APIs/data structures
- `struct juli_spec` stores the AK4114 handle and whether analog I/O is enabled.
- GPIO definitions encode sample-rate family, clock multiplier, internal/external clock selection, AK5385 DFS/CKS pins, monitor routing enables, analog presence, and hardware mute.
- `juli_rates[]`, `gpio_vals[]`, and `juli_rates_info` map ALSA rates to Xilinx GPIO settings.
- `akm_juli_dac` describes the AK4358 with four stereo DAC channel groups: PCM, analog-input monitor, digital-output monitor, and digital-input monitor.
- `juli_mute_controls[]` provides master playback and monitor switches; `follower_vols[]` binds AKM volumes to the virtual master.
- `snd_vt1724_juli_cards[]` exports the board registration entry.

## Control flow
`juli_init()` allocates `juli_spec`, creates the AK4114 receiver, installs its change callback, forces analog I/O enabled, creates the AK4358 AKM codec description, and overrides clock/rate callbacks in `ice`. During rate changes, `juli_set_rate()` changes GPIO rate bits and puts the VT1724 in S/PDIF-master-style external clock mode because the board's external logic supplies the clock. `juli_akm_set_rate_val()` updates AK5385 GPIOs, cold-resets the AC97 block used for codec reset signaling, changes AK4358 DFS bits, and reinitializes the AK4114. `juli_add_controls()` builds AKM controls, monitor/mute switches, a virtual master, and AK4114 capture controls.

## Dependencies
The implementation depends on the common VT1724 I2C helpers, GPIO accessors, AKM4xxx helper layer, AK4114 helper layer, ALSA controls/TLVs, and `envy24ht.h` register definitions. It relies on `ice1724.c` to call `chip_init`, `build_controls`, S/PDIF open hooks, and PM callbacks.

## Integration points
The file plugs into `ice->hw_rates`, `ice->is_spdif_master`, `ice->get_rate`, `ice->set_rate`, `ice->set_mclk`, `ice->set_spdif_clock`, and `ice->spdif.ops.open`. The AK4114 change callback updates codec rate settings when S/PDIF input rate changes. Under PM sleep, `juli_suspend()` and `juli_resume()` are assigned to the common driver's PM hooks.

## Risks
The analog daughterboard detection is disabled and `spec->analog` is forced, so unusual digital-only hardware could be misrepresented. Comments document unresolved monitor-routing behavior, with only some monitor paths known to work correctly. Clocking is nonstandard: the common driver sees a S/PDIF-master bit even when the board is clocked by external onboard logic. Rate changes include a cold reset that affects codecs, so ordering and muting are important.

## Test/build signals
Build signals include successful linkage with AK4114 and AKM4xxx helpers plus the `snd_vt1724_juli_cards` table. Runtime signals include detection as `"ESI Juli@"`, AK4114 capture controls, virtual master volume, monitor switches, valid rate constraints from 16 kHz to 192 kHz, correct S/PDIF capture rate locking when externally clocked, and clean suspend/resume with AK4358 and AK4114 restored.
