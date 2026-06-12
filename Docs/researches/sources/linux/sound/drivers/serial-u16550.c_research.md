# Research: sources/linux/sound/drivers/serial-u16550.c

## Purpose

`serial-u16550.c` implements an ALSA raw MIDI driver for UART16550-compatible serial MIDI adapters. It supports direct I/O port probing, optional IRQ or polling operation, multiple adapter protocols, multiple logical inputs/outputs, and buffering for serial transmission.

## Important APIs and Data Structures

- Module parameters configure `index`, `id`, `enable`, `port`, `irq`, `speed`, `base`, `outs`, `ins`, `adaptor`, and `droponfull`.
- `struct snd_uart16550` stores the ALSA card/rawmidi, substream arrays, open state, spinlock, UART I/O base/IRQ, divisor state, FIFO state, adapter type, routing state, transmit ring buffer, drop mode, and polling timer.
- Adapter types include Soundcanvas, MS-124T, MS-124W single-addressed, MS-124W multiple-burst, and generic.
- Core helpers include `snd_uart16550_detect()`, `snd_uart16550_do_open()`, `snd_uart16550_do_close()`, `snd_uart16550_io_loop()`, `snd_uart16550_output_write()`, and `snd_uart16550_rmidi()`.
- Probe and module lifecycle are handled through a synthetic `platform_driver` and per-card platform devices.

## Control Flow

Module initialization registers the platform driver and then registers enabled platform devices. Platform probe validates the adapter type and requested input/output counts, creates the ALSA card, detects the UART at the configured I/O port, requests the IRQ when available, computes the baud divisor, initializes timers and adapter state, creates the raw MIDI component, names the card, and registers it.

Opening the first input or output configures the UART: FIFOs are cleared and enabled, the divisor is saved and changed if needed, line control is set to 8N1, modem-control lines are set according to adapter power/routing requirements, receive/transmit/modem interrupts are enabled according to IRQ and adapter mode, and stale interrupt conditions are cleared. Closing the last stream disables interrupts, updates modem-control lines, clears interrupt status, and restores the old divisor.

The interrupt handler reads IIR to acknowledge the UART, then runs `snd_uart16550_io_loop()` under `open_lock`. The loop receives bytes while data-ready is set, routes them to the selected input substream, warns on overrun, and drains the transmit ring to the UART FIFO or CTS-gated output path. In polling mode, a timer invokes the same loop. Output trigger calls `snd_uart16550_output_write()`, which pulls bytes from ALSA, emits adapter-specific routing bytes such as `0xf5` for Soundcanvas/generic or address bytes for MS-124W M/B, and buffers or drops data according to `droponfull`.

## Dependencies

The file depends on platform devices, I/O port allocation, direct `inb()`/`outb()` access to UART registers, optional IRQs, timers/jiffies, spinlocks, and ALSA card/rawmidi APIs. It uses constants from `<linux/serial_reg.h>` and kernel module parameter helpers including `module_param_hw_array()` for I/O ports and IRQs.

## Integration Points

ALSA userspace interacts with the raw MIDI streams created by `snd_uart16550_rmidi()`. The driver integrates with legacy hardware through configured I/O port and IRQ parameters rather than device-tree or bus discovery. Platform devices are only internal scaffolding for creating ALSA card instances.

## Risks

The driver performs direct hardware I/O and can disturb real UART hardware if the wrong port is configured. The divisor calculation assumes `base / speed` is nonzero and produces the actual speed from that divisor. IRQ failure silently falls back to polling, which changes latency and CPU behavior. Transmit buffering is a large ring protected by `open_lock`; routing bytes and running-status restoration make output ordering sensitive. Input trigger state is tracked but receive delivery is gated by input-open and substream presence, not by the input-trigger bit.

## Test and Build Signals

Build signals include successful compilation with ISA-style I/O port access and ALSA raw MIDI enabled. Runtime signals include UART detection through scratch-register tests, expected fallback to polling when IRQ is unavailable, raw MIDI stream counts adjusted for adapter type, stable open/close restoring divisor and modem lines, MIDI receive without UART overrun warnings, transmit without buffer overrun warnings, and correct routing for Soundcanvas, MS-124T, MS-124W, and generic modes.
