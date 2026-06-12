# Research: sources/linux/drivers/media/radio/si470x/radio-si470x-common.c

## Purpose
This file implements bus-independent V4L2, tuning, seek, RDS read, and control logic for Silicon Labs Si470x FM radio receivers.

## Important APIs/Data Structures
- Module parameters `space`, `de`, `tune_timeout`, and `seek_timeout` configure channel spacing, de-emphasis, and operation timeouts.
- `bands[]` describes supported FM frequency ranges and seek/RDS capabilities.
- Exported APIs include `si470x_set_freq()`, `si470x_start()`, `si470x_stop()`, `si470x_ctrl_ops`, and `si470x_viddev_template`.
- `struct si470x_device` fields used here include register cache, RDS ring buffer, completion, bus callbacks, and transport-specific open/release/querycap hooks.

## Control Flow
Transport drivers populate `get_register`, `set_register`, file-op hooks, and querycap hooks, then reuse this file's V4L2 video template. Frequency setting computes a channel from band base plus spacing and waits on a completion for tune completion. Seek configures direction/wrap/band, starts hardware seek, waits for completion, clears the seek bit, and reports timeout/failure. Read/poll lazily enables RDS and drains 3-byte RDS blocks from the ring buffer.

## Dependencies
The common code depends on `radio-si470x.h`, V4L2 core/ioctl/control/event APIs, wait queues, completions, user-copy helpers, and transport-provided register access.

## Integration Points
`radio-si470x-i2c.c` and `radio-si470x-usb.c` share this implementation by embedding `struct si470x_device` and assigning bus-specific callbacks. The common V4L2 template delegates querycap/open/release to the transport layer while owning the rest of the ioctl surface.

## Risks
Correct operation depends on transport interrupt paths completing `radio->completion` and filling RDS buffers. RDS ring-buffer operations are simple producer/consumer index updates, so transport-side synchronization matters. The source snapshot contains an extra brace after `si470x_stop()`, a build-breaking risk if present in compiled sources.

## Test/Build Signals
Build should confirm exported symbols resolve for both transports. Runtime tests should include start/stop, frequency set/get, band switching, seek timeout/failure handling, RDS read/poll, volume/mute controls, and both auto-updated and explicitly-read RSSI status paths.
