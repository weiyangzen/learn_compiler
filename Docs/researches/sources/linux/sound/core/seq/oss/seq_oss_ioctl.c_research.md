# Research: sources/linux/sound/core/seq/oss/seq_oss_ioctl.c

Purpose

This file implements OSS sequencer ioctl handling for timer control, reset/sync, synth and MIDI information, queue counts, out-of-band events, MIDI pretime, and fallback synth-specific commands.

Important APIs/Data Structures

- Main API: `snd_seq_oss_ioctl(struct seq_oss_devinfo *dp, unsigned int cmd, unsigned long carg)`.
- Helper paths copy `struct synth_info`, `struct midi_info`, raw 8-byte event records, and integer arguments to/from userspace.
- Timer commands are delegated to `snd_seq_oss_timer_ioctl`.
- Synth and MIDI queries delegate to `snd_seq_oss_synth_make_info`, `snd_seq_oss_synth_ioctl`, and `snd_seq_oss_midi_make_info`.

Control Flow

The switch statement groups timer ioctls first, then reset/sync and queue status commands, device-count queries, synth/MIDI info, out-of-band event dispatch, write threshold updates, and read pretime updates. Unknown write-mode commands are passed to synth ioctl handling; unknown read-only commands return an I/O error.

Dependencies

It depends on OSS device state, read and write queue headers, timer, synth, MIDI, and event conversion helpers. It uses standard Linux user-copy helpers and OSS sequencer ioctl constants from included ALSA headers.

Integration Points

`seq_oss.c` routes file ioctl calls here. `seq_oss_rw.c` and queue files provide the counts and sync behavior exposed through ioctls. Timer, synth, MIDI, and event conversion files implement delegated behaviors.

Risks

Ioctl ABI handling is sensitive to userspace pointer validation and command semantics. `SNDCTL_SEQ_SYNC` busy-waits around write queue sync and must remain interruptible through signal checks. Threshold and pretime commands clamp values; mistakes can produce unbounded queue latency or invalid queue sizes.

Test/Build Signals

Runtime tests should issue timer, reset, sync, info, count, threshold, pretime, and out-of-band ioctls in compatible modes. Build with `CONFIG_COMPAT` indirectly exercises pointer-size assumptions through `seq_oss.c` compat forwarding.
