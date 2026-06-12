# Research: sources/linux/sound/parisc/harmony.c

## Purpose

`harmony.c` implements the ALSA driver for the HP Harmony audio chipset found on PA-RISC GSC/Lasi workstations. It discovers PA-RISC devices, creates an ALSA card, exposes one playback and one capture PCM stream, manages DMA buffers and hardware next-address registers, provides mixer gain controls, and handles suspend-like teardown through ALSA device lifetime hooks.

## Important APIs and Data Structures

- Driver registration: `snd_harmony_driver`, `alsa_harmony_init()`, and `alsa_harmony_fini()`.
- Device creation and lifetime: `snd_harmony_probe()`, `snd_harmony_create()`, `snd_harmony_free()`, and `snd_harmony_dev_free()`.
- PCM operations: `snd_harmony_playback_ops` and `snd_harmony_capture_ops` provide open, close, prepare, trigger, and pointer callbacks.
- Hardware helpers wrap MMIO access, reset, interrupt enable/disable, mute/unmute, and control register programming.
- Mixer controls are generated from `snd_harmony_controls[]` using gain field positions from `harmony.h`.
- `snd_harmony_interrupt()` handles playback-next and record-next interrupts and updates DMA next addresses or fallback buffers.

## Control Flow

Module init registers a PA-RISC driver with a small device ID table. Probe allocates an ALSA card, creates `struct snd_harmony`, remaps the hardware address, requests the device IRQ, initializes PCM and mixer support, fills card names, registers the card, and stores the card in PA-RISC driver data.

PCM initialization disables interrupts, creates one playback and one capture PCM device, assigns callbacks, allocates lifetime "graveyard" and "silence" DMA pages, and preallocates managed PCM DMA buffers up to `MAX_BUF_SIZE`. Open callbacks set hardware constraints to the fixed rate list and integer period counts. Prepare callbacks reject the opposite active stream, set buffer size/count, rate bits, format bits, mono/stereo state, program the control register, and record the runtime DMA address.

Trigger start writes playback/capture next-address registers, points the inactive direction at the fallback buffer, unmutes, marks playback or capture active, and enables interrupts. Trigger stop clears active state, mutes, redirects the stopped stream to a fallback buffer, and disables interrupts. The interrupt handler disables interrupts while reading status, advances the active DMA ring by one period, writes the next DMA address, increments stats, calls `snd_pcm_period_elapsed()`, and re-enables interrupts. If no active substream exists, it writes silence or graveyard buffer addresses instead.

Mixer callbacks read and update the cached gain word under `mixer_lock`, then write `HARMONY_GAINCTL`. The mixer reset path mutes, resets hardware, restores default gain, and unmutes.

## Dependencies

The driver depends on Linux module, IRQ, spinlock, DMA mapping, I/O remapping, PA-RISC device APIs, and ALSA core/PCM/control/info APIs. It depends on `harmony.h` for register offsets, bitfields, buffer sizes, and private state definitions.

## Integration Points

Kconfig symbol `SND_HARMONY` and `sound/parisc/Makefile` build this file as `snd-harmony`. ALSA integrates the card, PCM device, controls, DMA buffers, and period notifications. The PA-RISC bus matches `snd_harmony_devtable` and supplies HPA/IRQ resources. The register contract comes from `harmony.h`.

## Risks

Playback and capture reject each other in prepare/trigger, despite advertising joint-duplex style capabilities, so duplex behavior is intentionally constrained. `harmony_wait_for_control()` busy-waits without a timeout, which can hang if hardware never clears the command bit. Pointer callbacks subtract current hardware address from the runtime base and return zero if out of range; stale or wrapped hardware addresses can cause position glitches. DMA fallback buffers are lifetime allocations and must be freed on all error paths. Interrupt handling calls period elapsed outside the inner lock, so state changes around stop/close must remain ordered.

## Test/Build Signals

Build signals include successful PA-RISC ALSA compilation with `CONFIG_SND_HARMONY` and no missing Harmony register definitions. Runtime signals include probe success with mapped HPA/IRQ, ALSA card registration, available PCM playback/capture devices with fixed rates from 5512 to 48000 Hz, mixer controls for master/capture/monitor/routes/output switches, period interrupts increasing stats and advancing DMA, and clean card free releasing IRQ, MMIO, and DMA pages.
