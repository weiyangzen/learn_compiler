# Research: sources/linux/sound/pci/echoaudio/midi.c

## Purpose
This file implements Echoaudio raw MIDI support for cards that define `ECHOCARD_HAS_MIDI`. It provides low-level DSP MIDI input/output control, MIDI time-code timestamp filtering, ALSA rawmidi open/close/trigger callbacks, and rawmidi device creation.

## Important APIs/Data Structures
Important functions include `enable_midi_input()`, `write_midi()`, `mtc_process_data()`, `midi_service_irq()`, the `snd_echo_midi_*` rawmidi callbacks, and `snd_echo_midi_create()`. It uses `chip->comm_page->flags`, `midi_input`, `midi_output`, `midi_out_free_count`, `chip->midi_buffer`, `chip->mtc_state`, `chip->midi_in`, `chip->midi_out`, and the timer fields `timer`, `tinuse`, and `midi_full`.

## Control Flow
Input is enabled by setting `DSP_FLAG_MIDI_INPUT` and sending `DSP_VC_UPDATE_FLAGS`. On IRQ, `midi_service_irq()` reads the count from `comm_page->midi_input[0]`, walks the DSP-provided words, skips timestamp words following MIDI time-code `0xF1`, and stores real MIDI bytes in `chip->midi_buffer`. Output is timer-driven: the trigger callback arms or removes a timer, `snd_echo_midi_output_write()` peeks bytes from ALSA rawmidi, calls `write_midi()`, acknowledges transmitted bytes, and reschedules according to MIDI byte time when the DSP FIFO is full.

## Dependencies
This file depends on `echoaudio_dsp.h` MIDI buffer sizes and states, `wait_handshake()`, `clear_handshake()`, `send_vector()`, `get_dsp_register()`, and ALSA rawmidi APIs. It also assumes the including card has a DSP firmware with MIDI buffers in the standard `comm_page` layout.

## Integration Points
The common IRQ path in `echoaudio_dsp.c` calls `midi_service_irq()` when MIDI input data is present. Board wrappers such as Layla20, Layla24, and Mia include this file after the common Echoaudio code has provided the low-level helpers. ALSA userspace sees the resulting duplex rawmidi device.

## Risks
The output path depends on polling rather than output interrupts, so timer lifetime and locking are critical. The MTC parser intentionally drops non-MIDI timestamp words; mistakes here would corrupt MIDI streams. `write_midi()` rejects zero or oversized writes and returns zero when the DSP is not ready, so callers must handle backpressure.

## Test/Build Signals
Build coverage comes only from MIDI-capable board modules. Runtime signals include rawmidi device creation, input trigger toggling, IRQ-delivered MIDI bytes, timer-driven output under FIFO-full conditions, and clean timer deletion on close/trigger down.
