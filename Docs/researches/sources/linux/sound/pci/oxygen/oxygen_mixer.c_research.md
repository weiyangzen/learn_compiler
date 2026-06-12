# Research: sources/linux/sound/pci/oxygen/oxygen_mixer.c

## Purpose
This file creates and implements the common ALSA mixer/control surface for Oxygen cards: DAC volume/mute, stereo upmix routing, S/PDIF controls, input monitors, AC'97 capture/front-panel controls, and model-specific filtering.

## Important APIs/Data Structures
The exported functions are `oxygen_mixer_init()`, `oxygen_update_dac_routing()`, and `oxygen_update_spdif_source()`. Important data includes common `snd_kcontrol_new` arrays, S/PDIF output/input control arrays, monitor controls keyed by `device_config`, AC'97 control templates, TLV dB scales, and the `chip->controls[]` back-reference table for controls needing notifications.

## Control Flow
`oxygen_mixer_init()` adds common controls, conditionally adds S/PDIF, monitor, AC'97, and front-panel controls, then calls `model.mixer_init()`. Put callbacks lock the relevant mutex or spinlock, update cached `struct oxygen` state, write hardware registers, and notify ALSA when control state changes. DAC routing maps stereo or multichannel playback to hardware DAC source fields and lets models adjust final routing.

## Dependencies
The file depends on ALSA control/TLV/asoundef APIs, `oxygen.h`, `oxygen_regs.h`, `cm9780.h`, AC'97 register definitions, and model callbacks for DAC volume/mute, center/LFE mix, AC'97 switch side effects, and control filtering.

## Integration Points
PCM open/close and hw_params paths call S/PDIF and DAC routing update functions. Board drivers influence exposed controls through `device_config`, `control_filter`, and callback fields in `struct oxygen_model`.

## Risks
The source snapshot contains an extra closing brace in `oxygen_update_spdif_source()`, which is a likely compile-time risk. Mixer writes directly alter live routing, so locking and state consistency are important. AC'97 source controls intentionally enforce mutual exclusion; regressions can expose feedback or wrong capture paths.

## Test/Build Signals
Build signal is successful compilation of the common library. Runtime signals include visible ALSA controls matching board capabilities, correct S/PDIF status updates, working upmix modes, and reliable AC'97 capture switching.
