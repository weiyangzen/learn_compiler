# Research: sources/linux/include/uapi/sound/sb16_csp.h

## Purpose
This UAPI header defines hwdep controls for the Sound Blaster 16/AWE32 CSP/ASP processor, including microcode loading and playback/record control.

## Important APIs/Data Structures
Mode, load, sample-width, channel, rate, state, and QSound constants describe supported CSP operation. The important structs are `snd_sb_csp_mc_header`, `snd_sb_csp_microcode`, `snd_sb_csp_start`, and `snd_sb_csp_info`. Ioctls include `INFO`, `LOAD_CODE`, `UNLOAD_CODE`, `START`, `STOP`, `PAUSE`, and `RESTART`.

## Control Flow
Userspace queries `INFO`, loads a RIFF-like microcode blob with `LOAD_CODE`, starts the CSP with sample width/channel parameters, then controls execution with stop/pause/restart ioctls.

## Dependencies
The file relies on ioctl macros from the including environment. It deliberately uses `_IOC()` for `LOAD_CODE` to bypass architecture ioctl size-limit checks for the large microcode struct.

## Integration Points
It integrates with ALSA hwdep support in the SB16 CSP driver and legacy userspace tools that manage CSP codec functions.

## Risks
Large fixed-size microcode payloads make ioctl size handling architecture-sensitive. The ABI uses legacy integer widths and packed expectations, so compat paths must copy structures carefully.

## Test/Build Signals
Build signals include successful UAPI compilation on architectures with smaller ioctl size fields. Runtime signals include microcode load success, state transitions in `snd_sb_csp_info`, and correct accepted format reporting.
