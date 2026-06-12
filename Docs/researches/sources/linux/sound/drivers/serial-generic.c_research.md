# Research: sources/linux/sound/drivers/serial-generic.c

## Purpose

`serial-generic.c` implements a generic ALSA raw MIDI driver over the Linux serdev bus. It is intended for device-tree-described serial MIDI endpoints with compatible string `"serial-midi"` and uses serdev operations rather than direct UART register access.

## Important APIs and Data Structures

- `struct snd_serial_generic` stores the serdev device, ALSA card/rawmidi objects, input/output substreams, selected baud rate, file mode bits, transmit work item, transmit state bits, and a 256-byte staging buffer.
- File mode bits track input open, output open, and trigger state; transmit state bits serialize scheduled writes and wakeups.
- Serdev callbacks are `snd_serial_generic_receive_buf()` and `snd_serial_generic_write_wakeup()`.
- RawMIDI callbacks are split into input and output open/close/trigger handlers, plus output `drain`.
- `snd_serial_generic_probe()` creates the ALSA card and raw MIDI device for a matched serdev endpoint.

## Control Flow

Probe allocates a devm-managed ALSA card with private driver data, names the card using the serial controller number, parses `current-speed` from device tree or defaults to 38400 baud, initializes transmit work, creates one input and one output raw MIDI stream, attaches serdev callbacks, stores driver data in the serdev device, and registers the card.

Opening either raw MIDI direction calls `snd_serial_generic_ensure_serdev_open()`, which opens the serdev port only when no direction is already open and then applies the configured baud rate. Input close and output close clear their mode bits and close the serdev port once no file mode bits remain.

Transmit is asynchronous. Output trigger sets or clears the output-triggered bit and, on start, schedules `snd_serial_generic_tx_work()`. The work function peeks bytes from ALSA raw MIDI, writes them with `serdev_device_write_buf()`, acknowledges the number accepted, and stops when the transmit queue is empty, the output side closes, the write buffer accepts no bytes, or no wakeup was requested. Serdev write wakeup schedules the worker again. Receive callbacks push incoming bytes to the input substream when input is open.

## Dependencies

This file depends on serdev, OF device matching, workqueues, bit operations, and ALSA raw MIDI/card APIs. It reads the `current-speed` device-tree property and uses `serdev_device_open()`, `serdev_device_set_baudrate()`, `serdev_device_write_buf()`, `serdev_device_write_flush()`, and `serdev_device_close()` for serial transport.

## Integration Points

The driver binds through `module_serdev_device_driver()` and `of_match_table`, so platform firmware supplies the serial endpoint. ALSA userspace sees a `SerialMIDI-N` card with duplex raw MIDI streams. Serdev controller callbacks are the bridge between UART receive/write-ready events and ALSA raw MIDI queues.

## Risks

The receive callback gates delivery on input-open rather than input-triggered, even though an input trigger bit is maintained; that is intentional behavior in this file but can surprise callers expecting trigger to suppress input. The output worker assumes `midi_output` remains valid while output is open and uses work cancellation in drain, so close/drain ordering matters. If `serdev_device_write_buf()` returns short writes repeatedly, progress depends on future write wakeups. Baud-rate mismatch is only warned about, not fatal.

## Test and Build Signals

Build signals include successful compilation with serdev, OF, and ALSA raw MIDI support. Runtime signals include binding to a `"serial-midi"` device-tree node, correct baud-rate selection or defaulting, card registration as `SerialMIDI-<nr>`, duplex raw MIDI operation, transmit progress after write wakeups, receive delivery while input is open, clean drain cancellation, and serdev close after both directions are closed.
