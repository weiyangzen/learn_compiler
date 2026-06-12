# Research: sources/linux/include/sound/wss.h

## Purpose
Declares the ALSA Windows Sound System/CS423x core structure, hardware type flags, register helpers, PCM/timer/mixer creation APIs, interrupt entry point, and mixer-control macros.

## Important APIs/Data Structures
- Structures: `snd_wss`, `resource`, `snd_card`, `snd_pcm`, `snd_pcm_substream`, `snd_timer`, `mutex`, `snd_pcm_hw_params`, `snd_ctl_elem_info`, `snd_ctl_elem_value`.
- Functions/helpers: `snd_wss_out`, `snd_wss_in`, `snd_cs4236_ext_out`, `snd_cs4236_ext_in`, `snd_wss_mce_up`, `snd_wss_mce_down`, `snd_wss_overrange`, `snd_wss_interrupt`, `snd_wss_create`, `snd_wss_pcm`, `snd_wss_timer`, `snd_wss_mixer`, and 9 more.
- Key macros/constants include `__SOUND_WSS_H`, `WSS_MODE_NONE`, `WSS_MODE_PLAY`, `WSS_MODE_RECORD`, `WSS_MODE_TIMER`, `WSS_MODE_OPEN`, `WSS_HW_DETECT`, `WSS_HW_DETECT3`, `WSS_HW_TYPE_MASK`, `WSS_HW_CS4231_MASK`, `WSS_HW_CS4231`, `WSS_HW_CS4231A`, `WSS_HW_AD1845`, `WSS_HW_CS4232_MASK`, and 28 more.

## Control Flow
ISA/PNP drivers create a `snd_wss`, configure resources, register PCM/timer/mixer devices, handle interrupts through `snd_wss_interrupt`, and use register helper functions for mode-change and codec access. Mixer macros expand into ALSA kcontrol definitions backed by get/put callbacks.

## Dependencies
Direct includes: `<sound/control.h>`, `<sound/pcm.h>`, `<sound/timer.h>`, `<sound/cs4231-regs.h>`.

## Integration Points
Connects legacy WSS-compatible cards to ALSA control, PCM, timer, DMA, and CS4231 register definitions.

## Risks
The header is shared by multiple drivers, so changes to structs, constants, or prototypes can create build breaks or ABI mismatches in consumers. Many cross-referenced structures make partial updates risky unless all constructors/parsers are updated together.

## Test/Build Signals
Build coverage comes from compiling the matching ALSA driver and any in-tree consumers. Runtime signals are successful probe/open/close flows and hardware behavior matching the declared constants and callbacks.
