# Research: sources/linux/sound/soc/intel/catpt/messages.h

## Purpose
`messages.h` defines the CATPT firmware IPC ABI used by the driver. It declares message header bitfields, status codes, stream/device/audio formats, module metadata structures, Dx context structures, notification payloads, and prototypes for the typed IPC wrappers.

## Important APIs/Data Structures
Major definitions include `union catpt_global_msg`, `union catpt_stream_msg`, `union catpt_notify_msg`, `struct catpt_fw_ready`, `struct catpt_fw_version`, `struct catpt_audio_format`, `struct catpt_ring_info`, `struct catpt_stream_info`, `struct catpt_ssp_device_format`, `struct catpt_dx_context`, and `struct catpt_mixer_stream_info`. Enumerations cover reply statuses, global message types, stream message types, stage actions, pin/path/stream IDs, PCM format/channel layout, module IDs, SSP interfaces and modes, Dx state/source types, and notification reasons.

## Control Flow
Macros such as `CATPT_GLOBAL_MSG()`, `CATPT_STREAM_MSG()`, and `CATPT_STAGE_MSG()` construct message headers for `messages.c`. Firmware-ready and notification messages are decoded in `ipc.c`. Stream allocation, PCM controls, suspend/resume, and sysfs queries use the prototypes defined here.

## Dependencies
The header forward-declares `struct catpt_dev` and otherwise relies on basic Linux integer types and ALSA-adjacent consumers. It is included by the main CATPT implementation files and by `core.h`.

## Integration Points
It is the contract between host driver and CATPT firmware. `loader.c` records module IDs and Dx memory info; `pcm.c` maps ALSA streams and controls to pin/stream/module IDs; `device.c` stores SSP format state; `ipc.c` uses the notification and reply header overlays.

## Risks
The bitfield layout and `__packed` structures are firmware ABI, so changes can silently break hardware communication. Some enum values have hardware meaning, including reserved pin IDs and module IDs. `FW_INFO_SIZE_MAX` bounds coredump hash extraction and sysfs firmware info reporting.

## Test/Build Signals
Compile-time signals include no structure/prototype mismatches across CATPT files. Runtime signals include firmware accepting generated headers, valid mailbox sizes in `catpt_fw_ready`, and correct stream IDs returned by allocation IPC.
