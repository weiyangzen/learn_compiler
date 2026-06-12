# Research: sources/linux/sound/ppc/awacs.c

## Purpose
This file implements low-level mixer, codec register, suspend/resume, and automute support for PowerMac AWACS and Screamer audio chips. It configures initial AWACS register state and creates ALSA controls tailored to specific PowerMac/iMac/PowerBook variants.

## Important APIs/Data Structures
- `snd_pmac_awacs_init()` is the exported initialization entry called by `powermac.c`.
- `snd_pmac_awacs_write()`, `snd_pmac_awacs_write_reg()`, and `snd_pmac_awacs_write_noreg()` send extended codec commands and maintain `chip->awacs_reg[]`.
- `struct awacs_amp` stores CUDA-controlled external amplifier state when available.
- Numerous `struct snd_kcontrol_new` arrays define AWACS/Screamer mixer controls, speaker/headphone switches, mic boost controls, and optional virtual master controls.
- `chip->set_format`, `chip->suspend`, `chip->resume`, `chip->detect_headphone`, and `chip->update_automute` are populated for integration with the common PMAC layer.

## Control Flow
Initialization determines machine subtype, seeds cached codec registers for mux, mute, volume, speaker routing, and Screamer extras, restores all registers, reads manufacturer/revision, optionally initializes a CUDA amplifier, chooses a headphone-detect bit mask, and registers model-specific mixer arrays. It then installs low-level callbacks and initializes automute state. Runtime ALSA control callbacks read and write cached codec registers under `reg_lock`; automute reacts to port-change notifications by muting or unmuting headphone/speaker paths and sending control notifications.

## Dependencies
The file depends on `pmac.h`, AWACS register masks from `awacs.h`, Open Firmware compatibility checks, ALSA control APIs, raw big/little-endian MMIO access, optional CUDA ADB support, and the common PMAC control/interrupt framework in `pmac.c`.

## Integration Points
`powermac.c` calls `snd_pmac_awacs_init()` for `PMAC_AWACS` and `PMAC_SCREAMER`. `pmac.c` calls `chip->set_format` during PCM prepare/trigger, calls suspend/resume callbacks during power management, and calls `update_automute` from the control IRQ. Mixer controls created here become user-facing ALSA controls.

## Risks
Machine-specific branches are dense and depend on exact Open Firmware compatibility strings and device IDs. The AWACS control write path uses polling timeouts and can continue after logging a timeout. `snd_pmac_awacs_put_volume()` returns `oldval != reg`, which appears suspicious because it compares the old register value to the register number instead of the new value. Automute must keep hardware mute state and ALSA control notifications synchronized across optional external amplifier paths.

## Test/Build Signals
Build signals require `snd-powermac` with optional CUDA paths depending on config. Runtime signals include correct mixer names, working volume/mute/mic controls for each AWACS/Screamer machine, headphone plug automute updates, no codec command timeout logs, and register restoration after suspend/resume.
