# Research: sources/linux/sound/core/pcm_compat.c

## Purpose
`pcm_compat.c` provides 32-bit and x32 compatibility ioctl handling for the ALSA PCM API when running on 64-bit kernels. It translates structure layouts, pointer widths, mmap sync formats, status records, hardware/software params, channel info, delay/rewind/forward calls, and interleaved/non-interleaved transfer requests.

## Important APIs and Data Structures
- Compatibility structs include `snd_pcm_hw_params32`, `snd_pcm_sw_params32`, `snd_pcm_channel_info32`, `compat_snd_pcm_status64`, `snd_xferi32`, and `snd_xfern32`.
- `snd_pcm_ioctl_hw_params_compat()` handles both `HW_REFINE32` and `HW_PARAMS32`.
- `snd_pcm_ioctl_sw_params_compat()` converts software params and recalculates 32-bit boundary behavior.
- `snd_pcm_ioctl_xferi_compat()` and `snd_pcm_ioctl_xfern_compat()` perform direct read/write and readv/writev calls with compat pointers.
- x32-specific sync/channel-info helpers are guarded by `CONFIG_X86_X32_ABI`.
- `snd_pcm_ioctl_compat()` dispatches compat commands.

## Control Flow
The compat ioctl entry extracts the PCM file and substream, disables old compat mmap use by setting `pcm_file->no_compat_mmap`, then dispatches by ioctl number. Layout-compatible ioctls are forwarded to `snd_pcm_common_ioctl()`. Layout-sensitive commands are unpacked from user memory, converted into native kernel structs, executed with normal ALSA PCM helpers, and copied back in compat layout.

For transfer ioctls, the code validates runtime state and stream direction, converts 32-bit user pointers via `compat_ptr()`, and calls `snd_pcm_lib_write/read` or `snd_pcm_lib_writev/readv`. Non-interleaved compat transfer copies up to 128 channel pointers into a kernel array before issuing the operation.

## Dependencies
- Included from `pcm_native.c`, so it relies on native PCM helpers and static functions visible from that compilation unit.
- Uses `<linux/compat.h>` and user-copy helpers.
- Calls core PCM functions such as `snd_pcm_hw_params()`, `snd_pcm_hw_refine()`, `snd_pcm_sw_params()`, `snd_pcm_status64()`, `snd_pcm_delay()`, `snd_pcm_rewind()`, and `snd_pcm_forward()`.

## Integration Points
- Hooks into the PCM file compat ioctl path through `snd_pcm_ioctl_compat()`.
- Shares sync pointer behavior with native mmap status/control records but adapts broken historic 32-bit layout in `snd_pcm_ioctl_sync_ptr_buggy()`.
- Updates runtime boundary after successful 32-bit `HW_PARAMS`.

## Risks
- User-copy paths must preserve exact ABI layouts; packed status structs and padding workarounds are fragile.
- `compat_snd_pcm_status64` assigns driver timestamp fields from audio timestamp values, which should be reviewed if timestamp semantics change.
- Non-interleaved transfer rejects more than 128 channels to bound pointer-array allocation.
- Boundary recalculation is needed to avoid exposing 64-bit runtime boundaries through 32-bit params.

## Test and Build Signals
- Build requires `CONFIG_COMPAT`; x32 paths require `CONFIG_X86_X32_ABI`.
- Run 32-bit ALSA PCM applications on a 64-bit kernel across hw/sw params, status, delay, rewind/forward, sync pointer, read/write, and readv/writev.
- Test old mmap sync pointer compatibility and x32-specific status/control layout where applicable.
