# Research: sources/linux/sound/pci/emu10k1/irq.c

## Purpose
`irq.c` implements the top-level interrupt handler for EMU10K1-family cards. It decodes the interrupt-pending register, dispatches to subsystem callbacks, acknowledges handled bits, and disables interrupt sources that are enabled without an installed handler.

## Important APIs and Data Structures
- Entry point: `snd_emu10k1_interrupt(int irq, void *dev_id)`.
- Device state: `struct snd_emu10k1`, including `port`, `card`, `voices`, `timer`, and callback pointers such as `capture_interrupt`, `midi.interrupt`, `dsp_interrupt`, `p16v_interrupt`, and `gpio_interrupt`.
- Per-voice dispatch uses `struct snd_emu10k1_voice`, `voice->use`, `voice->interrupt`, and loop/half-loop ack helpers.
- Hardware status and enable bits are represented by `IPR_*` and `INTE_*` register masks.

## Control Flow
The handler loops while `IPR` is nonzero. It treats all-ones status as suspected card removal and limits the loop to 1000 iterations to avoid a stuck interrupt storm. It first handles PCI errors and hardware volume events, then handles voice loop interrupts by reading CLIP low/high and half-loop registers, dispatching callbacks for active voices, and disabling voice interrupts for unused voices.

Capture, mic, EFX capture, MIDI ports, interval timer, S/PDIF status, FXDSP, P16V, and GPIO interrupts are each routed through callback pointers stored on `emu`. If a callback is absent, the corresponding interrupt-enable bit is disabled. After all known bits are processed, any residual status is logged, and the original status word is written back to `IPR` to acknowledge all pending bits from that iteration.

## Dependencies
This file depends on register definitions and helper functions from the EMU10K1 core: `snd_emu10k1_ptr_read()`, voice interrupt ack/disable helpers, `snd_emu10k1_intr_disable()`, and ALSA `snd_timer_interrupt()`. It also depends on callbacks installed by PCM, MIDI, FX8010, P16V, GPIO, and mixer/volume code elsewhere in the driver.

## Integration Points
The PCI setup code registers this function as the shared IRQ handler. PCM code receives period notifications through capture callbacks or per-voice callbacks. MIDI code receives UART status bits through `emu->midi` and `emu->midi2`. `timer.c` exposes the interval timer through ALSA timers, while `p16v.c` installs `emu->p16v_interrupt` for secondary interrupt status.

## Risks
All interrupt dispatch depends on callback pointers being cleared before stream teardown and installed before enabling the matching interrupt source. A missed acknowledge or a callback that leaves status asserted can create an interrupt storm. Voice loop processing uses `IPR_CHANNELNUMBERMASK` as an upper bound and reads CLIP/HLIP masks in low/high halves, so mismatched voice numbering can skip or overrun expected callbacks. The handler logs but still acknowledges unknown residual status, which avoids storms but can hide incomplete decoding.

## Test and Build Signals
Build coverage is part of the EMU10K1 PCI driver. Runtime signals include period elapsed events during playback and capture, ALSA timer interrupts when the timer is running, MIDI input/output activity, and absence of `emu10k1 irq routine failure`, `unhandled interrupt`, or `Suspected sound card removal` messages under normal operation. Shared-IRQ behavior should return `IRQ_NONE` only when no `IPR` bits are pending.
