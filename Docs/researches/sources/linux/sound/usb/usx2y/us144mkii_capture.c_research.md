# Research: sources/linux/sound/usb/usx2y/us144mkii_capture.c

## Purpose
This file implements ALSA capture operations and USB capture data handling for the US-144MKII driver. It receives raw 512-byte device blocks from the bulk capture endpoint, decodes the proprietary packed bit layout into four 24-bit channels, applies capture routing, and writes interleaved samples into the ALSA capture DMA buffer.

## Important APIs/Data Structures
It exports `tascam_capture_ops`, `tascam_capture_work_handler()`, and `capture_urb_complete()`. It uses `capture_ring_buffer`, read/write pointers, decode buffers, `capture_active`, `driver_capture_pos`, `capture_frames_processed`, and routing state from `struct tascam_card`.

## Control Flow
ALSA `open` stores the capture substream and installs `tascam_pcm_hw`; `prepare` resets capture counters and ring pointers; `pointer` reports feedback-clock-derived processed frames modulo the runtime buffer. `capture_urb_complete()` copies received bulk bytes into the ring buffer under the main lock, schedules `capture_work`, and resubmits the URB. The work handler drains complete 512-byte blocks, decodes them, routes channels, and writes S24_3LE bytes into ALSA memory.

## Dependencies
It depends on PCM helpers and constants from `us144mkii.h`/`us144mkii_pcm.h`, ALSA runtime buffer helpers, Linux workqueues, USB URB completion rules, and `process_capture_routing_us144mkii()` from `us144mkii_pcm.c`.

## Integration Points
Capture starts and stops through the shared `tascam_pcm_trigger()` implementation, while period elapsed notifications are driven by feedback URB completions in playback code. URBs are allocated and anchored by `us144mkii.c`.

## Risks
The ring buffer has no explicit overrun detection; fast producer/slow worker cases can overwrite unread capture bytes. Workqueue copying into ALSA memory is protected by the same spinlock used in URB completions, so large decode/write loops under lock may affect latency. Decode correctness depends on reverse-engineered bit positions.

## Test/Build Signals
Build should catch `tascam_capture_ops` linkage and helper declarations. Runtime validation needs `arecord` at all supported rates, capture routing control changes, xrun/overrun stress, disconnect during active capture, and inspection for malformed samples or period timing drift.
