# Research: sources/linux/include/uapi/sound/hdspm.h

## Purpose
This UAPI header defines the ALSA hwdep ioctl contract for RME HDSPM cards, exposing metering, clocking, LTC timecode, status, version, and mixer state to userspace tools.

## Important APIs/Data Structures
Key ioctl macros are `SNDRV_HDSPM_IOCTL_GET_PEAK_RMS`, `GET_CONFIG`, `GET_LTC`, `GET_STATUS`, `GET_VERSION`, and `GET_MIXER`. Important structs include `hdspm_peak_rms`, `hdspm_config`, `hdspm_ltc`, `hdspm_status`, `hdspm_version`, and the indirect `hdspm_mixer_ioctl`.

## Control Flow
Userspace opens the ALSA hwdep node, issues read-only ioctls, and receives snapshots. Mixer export is indirect: userspace supplies a `struct hdspm_mixer *` because the mixer matrix is too large for normal ioctl size encoding.

## Dependencies
The header depends on Linux fixed-width types through `<linux/types.h>` when built on Linux and on ioctl encoding macros from the surrounding ALSA/UAPI include environment.

## Integration Points
It integrates with the HDSPM ALSA driver and card-specific userspace mixers/meters. `HDSPM_MAX_CHANNELS` and mixer layout must match the driver and hardware matrix.

## Risks
The ABI exposes enum-sized fields and large fixed arrays, so layout changes would break existing tools. The indirect mixer pointer requires careful compat handling and user-copy validation.

## Test/Build Signals
Build signals are UAPI header compilation and ioctl number stability. Runtime signals include successful hwdep ioctl calls, correct 64-channel meter population, and mixer snapshots matching hardware state.
