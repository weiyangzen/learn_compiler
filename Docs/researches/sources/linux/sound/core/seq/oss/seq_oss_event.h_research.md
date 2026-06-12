# Research: sources/linux/sound/core/seq/oss/seq_oss_event.h

Purpose

This header defines the binary OSS sequencer event record layouts and declares conversion entry points used by the OSS sequencer layer.

Important APIs/Data Structures

- `SHORT_EVENT_SIZE` and `LONG_EVENT_SIZE` define 4-byte and 8-byte OSS record sizes.
- Record structs include `evrec_short`, `evrec_note`, `evrec_timer`, `evrec_extended`, `evrec_long`, `evrec_voice`, and `evrec_sysex`.
- `union evrec` overlays all record formats plus raw bytes and echo values.
- `ev_is_long` and `ev_length` derive record length from the event code.
- Declared APIs are `snd_seq_oss_process_event`, `snd_seq_oss_process_timer_event`, and `snd_seq_oss_event_input`.

Control Flow

Read/write code uses `ev_is_long` and `ev_length` to decide how many bytes to copy. Event conversion code inspects the union fields according to OSS event code and mode, then either fills ALSA sequencer events or produces OSS records for the read queue.

Dependencies

It includes `seq_oss_device.h`, which supplies `struct seq_oss_devinfo`, timer type declarations through included headers, and ALSA sequencer types.

Integration Points

This is consumed by `seq_oss_event.c`, `seq_oss_rw.c`, `seq_oss_readq.c`, `seq_oss_writeq.c`, `seq_oss_timer.c`, and ioctl out-of-band dispatch. It encodes the userspace ABI visible through OSS sequencer reads and writes.

Risks

The structs define ABI byte layout, so field reordering or type changes would break userspace. `ev_length` trusts the high bit of `code`; callers must still verify user buffer length before copying long records.

Test/Build Signals

Build all OSS sequencer objects. Runtime tests should verify that 4-byte and 8-byte OSS events are accepted and returned with expected lengths and field interpretation.
