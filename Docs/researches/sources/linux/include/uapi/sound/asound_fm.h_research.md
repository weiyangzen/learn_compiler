# Research: sources/linux/include/uapi/sound/asound_fm.h

## Purpose
This header defines the ALSA direct FM synthesis hwdep UAPI for OPL2/OPL3 devices. It lets userspace inspect FM mode, configure operator voices, play notes, set global FM parameters, switch OPL mode/connection, and manage SBI patches.

## Important APIs and Data Structures
Mode constants are `SNDRV_DM_FM_MODE_OPL2` and `SNDRV_DM_FM_MODE_OPL3`. Structures include `snd_dm_fm_info`, `snd_dm_fm_voice`, `snd_dm_fm_note`, `snd_dm_fm_params`, and fixed-size `sbi_patch`. IOCTLs include `SNDRV_DM_FM_IOCTL_INFO`, `RESET`, `PLAY_NOTE`, `SET_VOICE`, `SET_PARAMS`, `SET_MODE`, `SET_CONNECTION`, and `CLEAR_PATCHES`, plus OSS-compatible command numbers.

## Control Flow
A client opens the FM hwdep device, queries mode, optionally resets the chip, programs voices/operators, sets global AM/vibrato/rhythm parameters, and submits notes. OPL3-specific flows can set stereo/4-op connection behavior. Patch data can be written as SBI-style records and cleared through the hwdep ioctl.

## Dependencies
The header relies on ioctl encoding macros made available by ALSA or Linux userspace include context; it does not include `asound.h` directly. Data types are basic C integer types, avoiding Linux fixed-width dependencies.

## Integration Points
It integrates with ALSA hwdep FM drivers and legacy OSS-compatible FM userspace. It is adjacent to the generic hwdep interface in `asound.h`, which identifies hardware-dependent devices and provides the device node used by these IOCTLs.

## Risks
Most fields are small bitfields represented as bytes or integers without explicit masks in the structs; callers must constrain values to chip-supported ranges. OPL2 and OPL3 have different voice and connection capabilities, so userspace must honor `fm_mode`. Patch records are fixed-size and should be validated before writing.

## Test and Build Signals
Compile tests should include the header from a userspace translation unit with ioctl macros available. Functional tests should query info, reset, configure one voice, play key-on/key-off notes, switch OPL3 connection where supported, and verify invalid voice/operator indices are rejected by the driver.
