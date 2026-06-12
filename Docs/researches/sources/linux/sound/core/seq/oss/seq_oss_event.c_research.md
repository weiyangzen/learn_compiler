# Research: sources/linux/sound/core/seq/oss/seq_oss_event.c

Purpose

This file translates OSS sequencer event records into ALSA sequencer events and translates incoming ALSA events back into OSS read-queue records. It is the event-format bridge for `/dev/sequencer` and `/dev/music`.

Important APIs/Data Structures

- Public functions are `snd_seq_oss_process_event`, `snd_seq_oss_process_timer_event`, and `snd_seq_oss_event_input`.
- Internal translation helpers handle extended events, channel voice/common events, timer events, local events, old 4-byte events, note on/off, controls, echo, and synth raw events.
- It uses `union evrec` and the record layouts from `seq_oss_event.h`.
- Output ALSA events are represented by `struct snd_seq_event`.

Control Flow

Write-side flow calls `snd_seq_oss_process_timer_event` first to consume OSS timer commands. Non-timer events pass to `snd_seq_oss_process_event`, which switches on OSS record type and fills an ALSA event with destination, type, channel, note/control data, or synth/MIDI raw handling. Read-side flow enters through `snd_seq_oss_event_input`, receives ALSA events delivered to an OSS port, converts supported events into OSS records, and pushes them into the session read queue.

Dependencies

It depends on the shared device header, event record header, timer helper, synth and MIDI helpers, read queue helper, and OSS legacy event constants from ALSA headers.

Integration Points

`seq_oss_rw.c` uses this file to convert writes before dispatch/enqueue. `seq_oss_init.c` installs `snd_seq_oss_event_input` as the kernel port callback. MIDI and synth code provide destination mapping and raw-event handling. Timer code consumes tempo/start/stop commands before normal dispatch.

Risks

The OSS ABI has short, long, extended, sysex, timer, and legacy event encodings, so record-length checks and mode restrictions are critical. Invalid device indexes or unsupported commands must be ignored or rejected without corrupting the output event. Echo and sysex conversion can create feedback or truncation issues if queue limits are mishandled.

Test/Build Signals

Exercise writes of note, controller, program, pitchbend, sysex, timer, echo, and old-style events in both synth and music modes. Runtime signals include correct ALSA event destinations and readable OSS event records from subscribed MIDI/synth inputs.
