# Research: sources/linux/sound/usb/usx2y/us144mkii_playback.c

## Purpose
This file implements ALSA playback operations, playback isochronous URB completion, feedback endpoint processing, period notification, and fatal PCM stop handling for the US-144MKII driver.

## Important APIs/Data Structures
It exports `tascam_playback_ops`, `playback_urb_complete()`, `feedback_urb_complete()`, and `tascam_stop_pcm_work_handler()`. It uses feedback accumulator indices, `playback_frames_consumed`, `driver_playback_pos`, `last_period_pos`, `capture_frames_processed`, and the `us144mkii_frame_pattern_observer`.

## Control Flow
Playback `open` installs hardware capabilities and stores the substream. `prepare` resets playback and feedback counters, initializes feedback URBs, and primes playback URB packet descriptors with nominal packet sizes. `playback_urb_complete()` chooses per-packet frame counts from the feedback pattern when synchronized, copies ALSA ring-buffer data into the URB with wrap handling, applies playback routing in-place, and resubmits. `feedback_urb_complete()` parses device feedback bytes, updates future packet-size patterns, detects sync acquisition/loss, advances playback and capture frame counters, emits ALSA period notifications, and resubmits.

## Dependencies
It depends on ALSA PCM runtime helpers, USB isochronous URB APIs, workqueues, routing from `us144mkii_pcm.c`, and shared constants/state from `us144mkii.h`.

## Integration Points
The feedback endpoint is the driver clock for both playback and capture period accounting. `tascam_pcm_trigger()` starts feedback, playback, and capture URBs together. Fatal feedback loss schedules `stop_pcm_work`, which calls `snd_pcm_stop()` on active substreams.

## Risks
Feedback processing uses only the first feedback byte and clamps deltas into five generated patterns, so malformed feedback may produce audible drift before sync-loss triggers. Period counters are monotonic but pointer returns modulo buffer size. URB refcount and `active_urbs` decrement behavior is delicate on errors.

## Test/Build Signals
Runtime tests should cover playback at 44.1/48/88.2/96 kHz, long-running drift, period wakeups, feedback endpoint errors, underrun recovery, and simultaneous capture timing. Build validates the PCM ops and USB completion signatures.
