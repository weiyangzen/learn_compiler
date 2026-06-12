# Research: sources/linux/include/sound/vx_core.h

## Purpose
Declares the shared ALSA core for Digigram VX sound cards, including chip state, hardware callbacks, register/DSP helpers, PCM/MIDI/mixer setup, and interrupt support.

## Important APIs/Data Structures
- Structures: `firmware`, `device`, `vx_rmh`, `vx_ibl_info`, `vx_pipe`, `snd_pcm_substream`, `vx_core`, `snd_vx_ops`, `snd_vx_hardware`, `snd_card`, `snd_pcm`, `mutex`, and 1 more.
- Functions/helpers: `char`, `int`, `snd_vx_setup_firmware`, `snd_vx_load_boot_image`, `snd_vx_dsp_boot`, `snd_vx_dsp_load`, `snd_vx_free_firmware`, `snd_vx_irq_handler`, `snd_vx_threaded_irq_handler`, `vx_send_msg`, `vx_send_msg_nolock`, `vx_send_rih`, and 24 more.
- Key macros/constants include `__SOUND_VX_COMMON_H`, `VX_DRIVER_VERSION`, `SIZE_MAX_CMD`, `SIZE_MAX_STATUS`, `VX_MAX_PIPES`, `VX_MAX_PERIODS`, `VX_MAX_CODECS`, `SND_VX_HWDEP_ID`, `VX_ANALOG_OUT_LEVEL_MAX`, `vx_inb`, `vx_outb`, `vx_inl`, `vx_outl`, `vx_check_isr`, and 87 more.

## Control Flow
The header declares the state containers and public call sequence; driver code allocates the core structure, initializes hardware resources, registers ALSA devices, services interrupts or callbacks, then tears state down through the paired close/free helpers.

## Dependencies
Direct includes: `<sound/pcm.h>`, `<sound/hwdep.h>`, `<linux/interrupt.h>`.

## Integration Points
Integrates legacy ALSA core facilities with card-specific drivers, exposing state objects and callback/prototype contracts used by PCM, mixer, MIDI, timer, and hardware interrupt code.

## Risks
The header is shared by multiple drivers, so changes to structs, constants, or prototypes can create build breaks or ABI mismatches in consumers. The large macro surface increases the chance of name collisions or stale constants when synchronized with hardware documentation. Many cross-referenced structures make partial updates risky unless all constructors/parsers are updated together.

## Test/Build Signals
Build coverage comes from compiling the matching ALSA driver and any in-tree consumers. Runtime signals are successful probe/open/close flows and hardware behavior matching the declared constants and callbacks.
