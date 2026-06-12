# Research: sources/linux/sound/soc/intel/catpt/messages.c

## Purpose
`messages.c` provides typed wrappers for CATPT IPC commands. It converts driver-level operations such as firmware version query, stream allocation/free, SSP format programming, Dx entry, mixer info query, stream reset/pause/resume, volume, write position, and loopback mute into packed mailbox requests.

## Important APIs/Data Structures
Functions exported through `messages.h` include `catpt_ipc_get_fw_version()`, `catpt_ipc_alloc_stream()`, `catpt_ipc_free_stream()`, `catpt_ipc_set_device_format()`, `catpt_ipc_enter_dxstate()`, `catpt_ipc_get_mixer_stream_info()`, `catpt_ipc_reset_stream()`, `catpt_ipc_pause_stream()`, `catpt_ipc_resume_stream()`, `catpt_ipc_set_volume()`, `catpt_ipc_set_write_pos()`, and `catpt_ipc_mute_loopback()`. Internal packed input structures model stream allocation, set-volume, and set-write-position payloads.

## Control Flow
Each wrapper builds a `union catpt_global_msg` or `union catpt_stream_msg`, fills a `struct catpt_ipc_msg`, attaches payload and optional reply storage, and calls `catpt_dsp_send_msg()`. Stream allocation dynamically builds a payload where a module-entry array is inserted before persistent/scratch memory descriptors, then frees the temporary buffer after the send.

## Dependencies
The file depends on Linux slab allocation and local `core.h`, `messages.h`, and `registers.h`. It uses `catpt_to_dsp_offset()` for firmware-visible memory descriptors and `resource_size()` for persistent/scratch region sizes.

## Integration Points
`device.c`, `loader.c`, `pcm.c`, `sysfs.c`, and PM code call these wrappers rather than constructing headers directly. The return value is the raw firmware status, so callers that expose Linux errors generally apply `CATPT_IPC_RET()`.

## Risks
The stream-allocation payload uses `memmove()` to account for a flexible module-entry array; wrong offset or size calculations would misalign firmware fields. Callers must keep payload storage valid until `catpt_dsp_send_msg()` returns. Positive firmware statuses must be converted by callers. `catpt_ipc_set_volume()` stores `curve_duration` into a 64-bit field from a 32-bit argument.

## Test/Build Signals
Build signals are packed-structure layout compatibility with firmware definitions. Runtime signals include successful stream allocation returning `struct catpt_stream_info`, set-device-format success during BE PCM creation/resume, and volume/write-position IPCs succeeding under playback notification load.
