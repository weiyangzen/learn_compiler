# Research: sources/linux/sound/isa/wavefront/wavefront_synth.c

## Purpose
This file implements the ALSA low-level hardware-dependent interface for the Turtle Beach WaveFront ICS2115 wavetable synthesizer used by Maui, Tropez, and Tropez Plus cards. It handles command transport over ISA I/O ports, firmware booting, hardware reset/detection, sample/patch/program loading, multisample and alias handling, raw user WaveFront commands, and the hwdep ioctl entry points exposed to user space.

## Important APIs and Data Structures
Key exported entry points are `snd_wavefront_cmd()`, `snd_wavefront_synth_open()`, `snd_wavefront_synth_release()`, `snd_wavefront_synth_ioctl()`, `snd_wavefront_internal_interrupt()`, `snd_wavefront_start()`, and `snd_wavefront_detect()`. Internal helpers include `wavefront_read()`, `wavefront_write()`, `wavefront_wait()`, `wavefront_download_firmware()`, `wavefront_do_reset()`, `wavefront_send_sample()`, `wavefront_load_patch()`, and `wavefront_synth_control()`.

The command protocol is described by `struct wavefront_command`, `wavefront_commands[]`, and `wavefront_errors[]`. Device state is stored in `snd_wavefront_t` and `snd_wavefront_card_t` from `<sound/snd_wavefront.h>`, especially port addresses, IRQ state, debug flags, firmware/hardware versions, free DRAM, sample status, patch status, program status, ROM write-protection state, and FX presence. Patch input is organized through `wavefront_patch_info` plus union-like payloads such as `wavefront_sample`, `wavefront_patch`, `wavefront_program`, `wavefront_alias`, `wavefront_multisample`, and `wavefront_drum`.

Module parameters such as `wf_raw`, `fx_raw`, `ospath`, `wait_usecs`, `sleep_interval`, `sleep_tries`, `reset_time`, `ramcheck_time`, and `osrun_time` control boot/reset behavior, command polling, and firmware path selection. `MODULE_FIRMWARE(DEFAULT_OSPATH)` declares the `wavefront.os` firmware dependency.

## Control Flow
Command flow starts in `snd_wavefront_cmd()`: it looks up the command metadata, writes the command byte, optionally writes payload bytes, optionally reads response bytes, and validates ACK or explicit error responses. The helpers `munge_int32()`, `demunge_int32()`, `munge_buf()`, and `demunge_buf()` transform host-side values into the board protocol's 7-bit byte representation.

Patch loading enters through `snd_wavefront_synth_ioctl(WFCTL_LOAD_SPP)`, copies a `wavefront_patch_info` header from user space, dispatches by `subkey`, copies the referenced payload, and calls the matching sender. Sample transfer sends a synthesized sample header, streams sample blocks through `block_port`/`last_block_port`, handles unsigned GUS-style conversion, supports channel selection by skipping interleaved user samples, and waits for `WF_DMA_ACK` after each block. The WFCMD ioctl path copies a `wavefront_control`, performs special handling for driver-private commands and upload demunging, then copies results back to user space.

Detection first tries `WFC_FIRMWARE_VERSION` and `WFC_HARDWARE_VERSION`; failure marks the board raw, while `wf_raw` can force a firmware reload. Start-up may reset the card, download firmware sections through `request_firmware()`, wait for post-OS interrupts, set MPU emulation and voice count, detect/start the FX processor, collect sample/program/patch status, and finally unmute normal operation.

## Dependencies
The file depends on Linux ISA port I/O (`inb`, `outb`, `outw`), interrupt/waitqueue primitives, user-copy helpers, firmware loading, module parameters, ALSA core/hwdep infrastructure, and the WaveFront public definitions in `<sound/snd_wavefront.h>`. It also calls WaveFront MIDI/FX helpers such as `snd_wavefront_midi_enable_virtual()`, `snd_wavefront_midi_disable_virtual()`, `snd_wavefront_fx_detect()`, and `snd_wavefront_fx_start()`, which are implemented elsewhere in the same driver family.

## Integration Points
The primary external integration is the ALSA hwdep device, where user tools can issue `WFCTL_LOAD_SPP` and `WFCTL_WFCMD`. Card-level initialization calls `snd_wavefront_detect()` and `snd_wavefront_start()`, and the shared card interrupt handler calls `snd_wavefront_internal_interrupt()` for synth-side IRQ bookkeeping. Firmware integration goes through the kernel firmware loader using `wavefront.os`.

## Risks
Much of the code depends on exact hardware timing, status bits, and protocol quirks; command waits combine short busy-waits with sleeps and can return timeout-like generic failures. User pointers nested inside `wavefront_patch_info` are copied piecemeal, so validation must remain strict for sizes, sample numbers, and user access errors. The `WFC_DOWNLOAD_MULTISAMPLE` command mutates command metadata to carry a variable write count, which is fragile. Sample memory, ROM write protection, and patch/program usage flags are maintained locally and can become stale after unsupported direct commands. Register access and reset sequencing are hardware-specific and can leave the card muted or reset on failures.

## Test and Build Signals
This file builds as part of the WaveFront ISA driver and requires `wavefront.os` to exercise raw boot paths. Useful build signals are successful compilation of the WaveFront ALSA module and no unresolved references to MIDI/FX helpers. Runtime signals include kernel logs for firmware/hardware version, available DRAM, sample/patch/program status counts, successful ACKs for WaveFront commands, and functional hwdep patch loading. Failure signals include firmware request errors, missing reset interrupts, RAM-check failures, command read/write timeouts, bad DMA ACKs, and `-EFAULT`/`-EINVAL` from malformed user payloads.
