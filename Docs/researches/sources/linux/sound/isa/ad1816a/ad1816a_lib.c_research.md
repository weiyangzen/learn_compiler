# Research: sources/linux/sound/isa/ad1816a/ad1816a_lib.c

## Purpose
This file implements the low-level AD1816A/AD1815 ALSA support used by card drivers. It owns register access, chip probing, IRQ handling, ISA DMA programming, PCM operations, the AD1816A timer, suspend/resume register images, and mixer controls.

## Important APIs and Data Structures
The exported card-facing APIs are `snd_ad1816a_create()`, `snd_ad1816a_pcm()`, `snd_ad1816a_timer()`, and `snd_ad1816a_mixer()`, with PM helpers `snd_ad1816a_suspend()` and `snd_ad1816a_resume()` under `CONFIG_PM`. Important data lives in `struct snd_ad1816a`: I/O port, IRQ, DMA channels, `spinlock_t lock`, substream pointers, timer pointer, hardware/version fields, register image, and current mode bits. Static hardware descriptors include `snd_ad1816a_playback`, `snd_ad1816a_capture`, `snd_ad1816a_timer_table`, PCM ops tables, TLV dB scales, and `snd_ad1816a_controls[]`.

## Control Flow
`snd_ad1816a_create()` claims the I/O region, IRQ, and two DMA channels, initializes locking and card references, probes `AD1816A_VERSION_ID`, then resets the codec into a known interrupt/DSP/power state. PCM open calls `snd_ad1816a_open()` to reserve playback or capture mode and enable the corresponding interrupt. Prepare programs ISA DMA, sample rate, format, and period count registers. Trigger toggles playback or capture enable bits. The IRQ handler reads interrupt status, reports elapsed PCM periods or timer ticks, and acknowledges the interrupt. Close disables the interrupt and clears mode bits.

## Dependencies
The implementation depends on ISA I/O port access (`inb()`, `outb()`), ISA DMA helpers (`snd_dma_program()`, `snd_dma_pointer()`), ALSA PCM/timer/control APIs, and AD1816A register definitions from `sound/ad1816a.h`. It uses devm-managed I/O/IRQ/DMA acquisition where card creation provides a managed device.

## Integration Points
Card drivers call this library after discovering resources. The PCM device is attached to `chip->card` and uses `pcm->private_data = chip`; controls are added to the card mixer and access the same chip through `snd_kcontrol_chip()`. `card->sync_irq` is set to the chip IRQ so ALSA teardown can synchronize interrupt handling. The timer reports card-class timer ticks using the same hardware interrupt source as PCM.

## Risks
Register access relies on busy-wait polling with fixed timeouts; hardware that stays busy returns warnings and may still proceed because simple accessors ignore the busy-wait return value. Playback and capture use separate DMA channels and period count programming assumes the AD1816A base count unit (`period_bytes / 4 - 1`). `snd_ad1816a_trigger()` logs an invalid "what" value instead of the command in its warning, which can make diagnostics less direct. Mixer controls pack register metadata into `private_value`, so bitfield mistakes create silent control misbehavior.

## Test and Build Signals
Build coverage requires this object to resolve AD1816A register constants, ALSA PCM/timer/control symbols, and ISA DMA symbols. Runtime validation should cover card creation failure paths for busy port/IRQ/DMA, PCM open exclusivity by mode, playback and capture period interrupts, timer interrupts, mixer get/put updates, and PM register image save/restore.
