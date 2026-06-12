# Research: sources/linux/sound/drivers/vx/vx_mixer.c

## Purpose

`vx_mixer.c` implements common ALSA mixer controls and codec-level audio control for Digigram VX cards. It manages analog output levels, PCM playback/capture gains, output and monitoring switches, monitoring gains, capture source, clock mode, IEC958 status bits, and volatile VU/peak/saturation meters.

## Important APIs and Data Structures

- Exported/shared helpers include `vx_toggle_dac_mute()`, `vx_reset_codec()`, `vx_sync_audio_source()`, `vx_set_monitor_level()`, and `snd_vx_mixer_new()`.
- `union vx_codec_data` packs codec selector, register, and value fields for old codec writes.
- `struct vx_audio_level` describes which level/mute/monitor fields should be sent in a `CMD_AUDIO_LEVEL_ADJUST` command.
- `struct vx_vu_meter` stores saturated, VU, and peak readings from the DSP.
- `snd_kcontrol_new` templates define ALSA controls for output level, capture source, clock mode, gains, switches, IEC958 status/mask, VU meters, peak meters, and saturation.

## Control Flow

Codec reset calls the hardware reset callback, initializes old codecs when AKM-specific writes are unavailable, mutes analog outputs, and resets cached output levels. Mixer control put callbacks validate submitted values, take `mixer_mutex`, update cached state, and send codec writes or DSP commands through helpers such as `vx_set_analog_output_level()`, `vx_set_audio_gain()`, `vx_set_audio_switch()`, `vx_set_monitor_level()`, `vx_set_clock()`, and `vx_set_iec958_status()`.

`snd_vx_mixer_new()` sets the card mixer name, adds per-output master controls, per-output playback gain/switch/monitor controls, per-input capture gains, global capture source and clock mode controls, IEC958 controls, and volatile VU/peak/saturation controls. It then calls `vx_reset_audio_levels()` to initialize DSP audio levels to 0 dB and muted/default monitoring state.

## Dependencies

The file depends on ALSA core/control/TLV APIs, VX command helpers, VX hardware callbacks for codec writes and source changes, and shared clock/IEC958 helpers from `vx_uer.c`. DSP control depends on `vx_send_msg()` and command constants from `vx_cmd.h`.

## Integration Points

Mixer controls expose VX hardware state to ALSA userspace. PCM capture open uses `vx_set_monitor_level()` when monitoring is active. Clock-mode changes integrate with UER/internal clock code through `vx_set_clock()`. Firmware setup calls `snd_vx_mixer_new()` after PCM creation and before card registration.

## Risks

Mixer and DSP state must stay synchronized with cached arrays in `struct vx_core`; failed DSP commands can leave cached values updated even when hardware did not change. Audio source changes are suppressed while PCM is running, so userspace may set a target source that is applied later. Volatile meter getters ignore errors from `vx_get_audio_vu_meter()`, so stale or zero-like readings can be exposed during hardware failure. Codec register packing is endian-sensitive and must match device protocol.

## Test and Build Signals

Build signals include successful use of ALSA control and TLV APIs. Runtime signals include all expected controls appearing with correct indexes, master output TLV ranges from hardware descriptors, capture source options matching board type, clock mode changes updating clock source/frequency, IEC958 status writes changing UER bits, monitoring controls affecting capture monitoring, meter controls changing during audio, and no DSP errors during mixer initialization.
