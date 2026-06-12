# Research: sources/linux/sound/pci/pcxhr/pcxhr_mix22.c

## Purpose

This file implements the HR222/MIX22 stereo-card special hardware path for the PCXHR driver. It handles direct Xilinx/DSP byte-register access, AKM codec programming, HR222 clock selection, external clock measurement, GPIO/GPO, LTC gating, analog line/mic levels, source routing, IEC958 bit access, mic boost, and phantom-power mixer controls.

## Important APIs/Data Structures

- HR222 register macros define byte offsets under DSP port 2 for Xilinx config/status/frequency/CSUER/source/mic registers and DSP reset bits.
- `g_hr222_p_level[]` maps driver playback level indexes to nonlinear AKM codec attenuation codes.
- Exported setup/clock helpers include `hr222_sub_init()`, `hr222_sub_set_clock()`, and `hr222_get_external_clock()`.
- Exported utility/control helpers include `hr222_read_gpio()`, `hr222_write_gpo()`, `hr222_manage_timecode()`, `hr222_update_analog_audio_level()`, `hr222_set_audio_source()`, `hr222_iec958_capture_byte()`, `hr222_iec958_update_byte()`, and `hr222_add_mic_controls()`.
- ALSA controls for microphone volume, mic boost, and phantom power are declared locally and added only when `mgr->board_has_mic` is set.

## Control Flow

`hr222_sub_init()` marks analog support, detects microphone capability from Xilinx status, resets codec hardware through DSP reset bits, configures the AKM codec, and initializes mic boost. Clock changes compute a PLL register for internal mode or select AES sync/AES1 bits for external modes, mute the AKM codec, program frequency/config registers, update codec speed mode, cache real sample rate/current clock type, and unmute.

External clock detection verifies presence bits in CSUER, asks the Xilinx to calculate/save frequency, reads tick counts, converts them to a measured rate, and rounds to a supported sample rate. Analog capture updates program line-left, line-right, and mic levels together through a 32-bit serial transfer; playback updates program one AKM channel at a time. Source selection updates `xlx_cfg` to route line, digital, digital+SRC, mic, or line+mic and refreshes analog mute levels when needed.

IEC958 capture and playback bits are read/written one bit at a time through Xilinx RUER/CSUER registers. Mic controls mutate cached fields in `struct snd_pcxhr`, then call hardware helpers for input level, preamp boost, or phantom-power bit updates.

## Dependencies

The file depends on `pcxhr.h` for manager/chip state and clock enum values, `pcxhr_core.h` for shared clock/source context, and `pcxhr_mix22.h` for exported constants and prototypes. It uses Linux IO port and delay APIs plus ALSA control/TLV/asoundef helpers.

## Integration Points

Generic PCXHR code dispatches to this file whenever `mgr->is_hr_stereo` is true. `pcxhr.c` uses HR222 clock, external clock, GPIO, and LTC helpers. `pcxhr_hwdep.c` calls `hr222_sub_init()` after firmware load. `pcxhr_mixer.c` uses HR222 analog, source, IEC958, and mic-control helpers while presenting the same ALSA mixer surface shape as generic boards where possible.

## Risks

The code performs direct byte IO with cached register shadows (`xlx_cfg`, `xlx_selmic`, `dsp_reset`); stale shadows can overwrite unrelated bits. HR222 clock and source routing differs from generic PCXHR RMH IO, so generic changes cannot be blindly applied here. The playback level lookup table is large and index-sensitive. Mic/source interactions update multiple mute paths together, which makes invalid source states or missing mic capability checks user-visible.

## Test/Build Signals

Build should link HR222 helpers into `snd-pcxhr`. Runtime signals include HR222 probe detecting analog and optional mic support, stable internal and AES clock switching, readable GPIO proc entries, working GPO writes, correct line/mic/digital capture source routing, functioning mic boost and phantom controls on mic-capable boards, and IEC958 status reads/writes matching external equipment.
