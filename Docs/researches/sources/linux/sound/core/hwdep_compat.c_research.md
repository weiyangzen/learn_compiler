# Research: sources/linux/sound/core/hwdep_compat.c

## Purpose
This included file adds 32-bit compatibility ioctl support for the ALSA hwdep API. Its main job is translating a 32-bit DSP image descriptor into the native `snd_hwdep_dsp_image` layout.

## Important APIs/Data Structures
`struct snd_hwdep_dsp_image32` mirrors the compat ABI with 32-bit pointer and driver-data fields. `snd_hwdep_dsp_load_compat()` converts it. `snd_hwdep_ioctl_compat()` is the compat dispatcher used by `hwdep.c`.

## Control Flow
Compatible ioctl commands for protocol version, info, and DSP status are forwarded to the native ioctl with a compat pointer. `SNDRV_HWDEP_IOCTL_DSP_LOAD32` copies fixed fields, expands the user image pointer with `compat_ptr()`, then calls `snd_hwdep_dsp_load()`. Unknown commands are offered to the driver's optional `ops.ioctl_compat`; otherwise `-ENOIOCTLCMD` is returned.

## Dependencies
It depends on `linux/compat.h`, native hwdep structures and helpers from the including file, and driver-provided compat ioctl callbacks for private commands.

## Integration Points
`hwdep.c` includes this file under `CONFIG_COMPAT` and assigns `snd_hwdep_ioctl_compat` to the hwdep file operations. It shares native DSP load validation and state updates.

## Risks
The struct intentionally is not packed; changing layout would break the compat ABI. Pointer conversion must only be applied to user pointers, while scalar fields must preserve 32-bit values. Driver private ioctls need their own compat handling when layouts differ.

## Test/Build Signals
Build requires `CONFIG_COMPAT`. Runtime validation is a 32-bit hwdep client on a 64-bit kernel successfully running hwdep info/status calls and loading DSP images.
