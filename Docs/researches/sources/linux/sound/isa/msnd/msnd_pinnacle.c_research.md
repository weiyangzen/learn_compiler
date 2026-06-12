# Research: sources/linux/sound/isa/msnd/msnd_pinnacle.c

## Purpose
`msnd_pinnacle.c` is the board driver for Turtle Beach MultiSound Pinnacle/Fiji, and also the shared implementation included by the Classic wrapper. It handles card detection, ISA/PnP resource acquisition, DSP reset and firmware upload, shared-memory setup, interrupt dispatch, PCM/mixer/MIDI attachment, optional peripheral configuration, and power management.

## Important APIs/Data Structures
The file uses `struct snd_msnd` as its device state. Important local routines include `snd_msnd_eval_dsp_msg()`, `snd_msnd_interrupt()`, `snd_msnd_reset_dsp()`, `snd_msnd_init_sma()`, `upload_dsp_code()`, `snd_msnd_initialize()`, `snd_msnd_dsp_full_reset()`, `snd_msnd_calibrate_adc()`, `snd_msnd_attach()`, ISA match/probe callbacks, and PnP detect callbacks. Module parameters cover card index/id, `io`, `irq`, `mem`, write-delay behavior, calibration, PnP enablement, Pinnacle config port, digital daughterboard, MPU, IDE, joystick, and reset options.

## Control Flow
For non-PnP ISA, `snd_msnd_isa_match()` validates module parameters, optional Pinnacle configuration writes logical devices, then `snd_msnd_isa_probe()` allocates an ALSA card and fills `struct snd_msnd`. PnP probing activates audio and MPU PnP devices and copies their resources. Both paths call `snd_msnd_probe()` to reset and identify the card, then `snd_msnd_attach()` to request IRQ/I/O/memory, map SRAM, fully reset the DSP, create PCM and mixer devices, optionally create MPU-401 UART, disable the IRQ until opened, calibrate ADC, set capture source, and register the ALSA card. The interrupt handler drains `DSPQ`, dispatching playback and record completion messages to common queue helpers and ALSA period notifications.

## Dependencies
The driver depends on Linux ISA, ISA PnP, firmware, I/O memory, IRQ, and ALSA core/PCM/MPU APIs. It includes `msnd.h` plus either `msnd_pinnacle.h` or `msnd_classic.h`, and relies on `msnd.c` and `msnd_pinnacle_mixer.c` exports. Firmware files are declared with `MODULE_FIRMWARE()`.

## Integration Points
It is the integration point between MSND hardware and the common ALSA surfaces: `snd_msnd_pcm()` provides PCM, `snd_msndmix_new()` provides controls, `snd_mpu401_uart_new()` provides raw MIDI, and `snd_card_register()` exposes the card. PnP IDs advertise Pinnacle/Fiji cards with `BVJ0440`, `TBS0000`, and `TBS0001`.

## Risks
Firmware loading and SRAM layout must match the card type. The reset path is guarded by `F_RESETTING` and an `nresets` limit, so repeated failures may be suppressed. Some duplicate or suspicious statements exist in the source, such as repeated `case 0x2` and repeated Classic type assignment, which may be harmless but deserve compile attention. The manual config-port path can program DSP, MPU, IDE, and joystick logical devices and therefore has hardware side effects.

## Test/Build Signals
Build signals include successful compilation in Pinnacle and Classic modes with optional `CONFIG_PNP` and `CONFIG_PM`. Runtime signals are card revision logs, firmware upload success, no DSP reset timeout, ALSA PCM named `Hurricane`, mixer creation, optional MIDI creation, and period interrupts advancing playback/capture positions.
