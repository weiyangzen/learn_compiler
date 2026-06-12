# Research: sources/linux/sound/drivers/vx/vx_core.c

## Purpose

`vx_core.c` provides shared hardware and DSP-control infrastructure for Digigram VX ALSA drivers. It handles register polling, DSP message transfer, RIH interrupts, boot/DSP firmware transfer, IRQ dispatch, board reset, proc status reporting, power management, and allocation of `struct vx_core`.

## Important APIs and Data Structures

- Exported helpers include `snd_vx_check_reg_bit()`, `snd_vx_load_boot_image()`, `snd_vx_threaded_irq_handler()`, `snd_vx_irq_handler()`, `snd_vx_dsp_boot()`, `snd_vx_dsp_load()`, optional `snd_vx_suspend()`/`snd_vx_resume()`, and `snd_vx_create()`.
- Core DSP messaging uses `vx_send_msg_nolock()`, `vx_send_msg()`, `vx_send_rih_nolock()`, and `vx_send_rih()`.
- `struct vx_core` state includes the ALSA card, hardware descriptor, operations table, locks, IRQ RMH, chip status bits, firmware pointers, audio/clock state, and PCM/mixer state.
- Hardware-specific callbacks are supplied through `struct snd_vx_ops` for reset, register access side effects, DSP loading, codec control, IRQ validation, and optional extra controls.

## Control Flow

`snd_vx_create()` allocates a devres-managed `struct vx_core`, initializes locks and defaults, attaches it to the card, names the card from hardware metadata, and creates a read-only `vx-status` proc entry.

DSP message transfer starts by resetting the DSP `CHK` bit, writing the first command word to TX registers, triggering `IRQ_MESSAGE`, checking for errors, sending any remaining command words through `IRQ_MESS_READ_NEXT`, terminating multiword transfers, and reading the expected status words. The locked wrappers serialize callers through `chip->lock`.

Firmware boot resets the board, disables IRQ validation, loads the boot image as 24-bit words, and later loads the DSP image with checksum accumulation, DAC mute/unmute, interrupt acknowledgement, and IRQ validation. Board reset also resets codec state, internal clock, DSP, PCMCIA IRQ state, and IEC958 bits.

Interrupt handling is split between a hard IRQ handler and a threaded handler. The hard handler verifies initialization and asks hardware-specific code whether the interrupt belongs to the card. The threaded handler queries DSP event bits, handles fatal/frequency/time-code events, and forwards PCM-related events to `vx_pcm_update_intr()`.

## Dependencies

The file depends on Linux firmware, interrupt, delay, I/O, device resource, proc info, and power-management APIs, plus ALSA core/PCM/asoundef/info and local VX command definitions. It relies heavily on VX register access macros and hardware callbacks declared in `<sound/vx_core.h>`.

## Integration Points

Hardware-specific VX drivers call `snd_vx_create()`, provide the operations table, request firmware setup, and install the exported IRQ handlers. VX PCM, mixer, command, and UER files use the message/RIH helpers and shared state maintained here. ALSA proc exposes diagnostic status through `vx-status`.

## Risks

The DSP protocol is timing-sensitive and uses busy polling with timeouts on register bits. Locking is critical: `_nolock` helpers assume the caller already serialized access or is in a safe interrupt path. Stale/suspend/chip-init flags must be checked to avoid sending commands to unavailable hardware. Firmware images must have 24-bit word alignment, and resume must reload multiple firmware stages in order. IRQ event handling must avoid blocking hard IRQ context, hence the threaded split.

## Test and Build Signals

Build signals include successful linking of exported VX symbols into hardware-specific drivers. Runtime signals include firmware load success, `vx-status` showing Xilinx/device initialization, valid DSP support/version responses, IRQ acknowledgement without storms, frequency-change events updating detected rate, PCM interrupts driving buffer updates, suspend/resume firmware reload, and no DSP timeout or VX error-mask failures during mixer and PCM operations.
