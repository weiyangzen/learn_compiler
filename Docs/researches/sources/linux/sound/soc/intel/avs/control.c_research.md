# Research: sources/linux/sound/soc/intel/avs/control.c

## Purpose
Implements ALSA mixer control callbacks for AVS topology volume and mute controls backed by live DSP modules.

## Important APIs/data structures
Important APIs are `avs_control_volume_get/put/info()`, `avs_control_mute_get/put/info()`, helper `avs_get_kcontrol_adev()`, and `avs_get_volume_module()`. The callbacks use `struct avs_control_data`, `soc_mixer_control`, `avs_path_module`, and IPC volume/mute configuration structures.

## Control flow
Get callbacks locate the AVS device from DAPM, lock `path_mutex`, find the active PeakVol/Gain module by topology control ID, optionally fetch live DSP state via IPC, update cached values, and copy them to userspace. Put callbacks validate ranges, skip unchanged writes, lock the path mutex, update a live module via IPC if present, cache new values, and report whether the control changed.

## Dependencies
Depends on ASoC topology mixer controls, AVS path/module lists, GUID matching for PeakVol/Gain modules, IPC functions from `messages.h`, and `guard(mutex)` cleanup helpers.

## Integration points
Used by topology-created kcontrols whose `dobj.private` points to `avs_control_data`. It bridges ALSA control IO with active DSP path instances built elsewhere in the AVS pipeline code.

## Risks
The active module lookup walks shared path lists under a spinlock, while DSP IPC is issued after path mutex acquisition but outside that spinlock. Incorrect control IDs or missing private data cause controls to fall back to cached values and not affect DSP. Mute values are inverted when read from DSP (`!mute`).

## Test/build signals
Build requires AVS topology/control integration. Runtime signals are ALSA mixer get/put behavior, IPC errors on active streams, and preserved cached control values when paths are not active.
