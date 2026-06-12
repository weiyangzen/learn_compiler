# Research: sources/linux/sound/pci/pcxhr/pcxhr_mixer.c

## Purpose

This file implements ALSA mixer controls for PCXHR cards. It exposes analog playback/capture levels, playback mutes, per-stream digital playback levels/mutes, digital capture levels, monitoring levels/mutes, capture source selection, clock mode/rate controls, IEC958 playback/capture status controls, and initializes per-chip mixer state.

## Important APIs/Data Structures

- Analog level ranges and TLV scales are defined separately for generic PCXHR and HR222 stereo cards.
- Digital level constants define DSP mixer code range and zero level.
- Hardware update helpers include `pcxhr_update_analog_audio_level()`, `pcxhr_update_playback_stream_level()`, `pcxhr_update_audio_pipe_level()`, `pcxhr_set_audio_source()`, `pcxhr_iec958_capture_byte()`, and `pcxhr_iec958_update_byte()`.
- ALSA control templates cover master playback volume/switch, PCM playback/capture volume, PCM playback switch, monitoring volume/switch, capture source, clock mode, clock rates, and IEC958 masks/defaults.
- Exported `pcxhr_create_mixer()` builds the complete control set for every logical card in a manager.

## Control Flow

Each control callback locks `mgr->mixer_mutex`, reads or mutates cached fields in `struct snd_pcxhr` or `struct pcxhr_mgr`, validates ranges, then sends the minimal RMH hardware updates. Analog controls route to HR222 helpers for stereo cards and to generic `CMD_ACCESS_IO_WRITE` commands otherwise. Playback PCM controls update stream-level pan/volume with `CMD_STREAM_OUT_LEVEL_ADJUST`; capture PCM and monitoring controls use `CMD_AUDIO_LEVEL_ADJUST`.

Capture-source changes validate available enum items from board capabilities, update `chip->audio_capture_source`, and dispatch to HR222 direct-Xilinx routing or generic IO register/SRC codec programming. Clock mode changes validate visible clock choices, update `mgr->use_clock_type`, detect external clock rates when needed, and call `pcxhr_set_clock()` under setup locking. IEC958 controls read capture status from CS8420/CS8416-style registers or HR222 Xilinx bits and update playback bits one bit at a time.

`pcxhr_create_mixer()` initializes `mixer_mutex`, iterates all manager chips, adds controls according to playback/capture availability and board capabilities, adds clock controls only to card 0, calls HR222 mic control creation when appropriate, and seeds mixer defaults through `pcxhr_init_audio_levels()`.

## Dependencies

The file depends on `pcxhr.h` for mixer state, `pcxhr_core.h` for RMH commands, IO registers, and codec constants, `pcxhr_hwdep.h` for firmware-stage context, and `pcxhr_mix22.h` for HR222-specific operations. ALSA control, TLV, and IEC958 definitions provide the user-facing mixer API.

## Integration Points

`pcxhr_hwdep.c` calls `pcxhr_create_mixer()` after the main DSP firmware has initialized and PCM devices are created. Mixer callbacks call back into `pcxhr_core.c` through `pcxhr_send_msg()` and `pcxhr_write_io_num_reg_cont()`, and into `pcxhr.c` through `pcxhr_set_clock()`/`pcxhr_get_external_clock()`. HR222 branches integrate the generic mixer surface with direct hardware code in `pcxhr_mix22.c`.

## Risks

Many callbacks silently ignore out-of-range volume values for individual channels rather than failing the whole write, which can surprise callers. Clock mode changes combine `mixer_mutex` and `setup_mutex`, so lock ordering must remain consistent. IEC958 bit updates are multi-command operations with partial-update risk on transport failure. Control visibility depends on board capability flags detected during firmware setup; wrong flags expose invalid source or mic paths.

## Test/Build Signals

Build should resolve `pcxhr_create_mixer()` and all HR222/generic helper references. Runtime signals include expected mixer controls per card and board type, correct TLV ranges, functional analog/digital volume changes, source selection that changes hardware routing, clock mode/rate controls reporting external clocks, IEC958 status bytes matching hardware, and no RMH errors during mixer writes.
