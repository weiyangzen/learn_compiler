# Research: sources/linux/sound/usb/line6/driver.c

## Purpose
`driver.c` is the common Line 6 USB core. It handles raw/control message transport, MIDI/control receive dispatch, hwdep access for non-MIDI control devices, device probing, disconnect, and power management.

## Important APIs/data structures
Exported APIs include `line6_send_raw_message()`, `line6_send_raw_message_async()`, `line6_version_request_async()`, `line6_send_sysex_message()`, `line6_alloc_sysex_buffer()`, `line6_read_data()`, `line6_write_data()`, `line6_read_serial_number()`, `line6_probe()`, `line6_disconnect()`, and PM hooks. Internal `struct message` tracks async sends.

## Control flow
Probe creates an ALSA card, stores `usb_line6`, sets the configured altsetting, derives endpoint properties, initializes control listening if supported, calls device-private init, and leaves the device attached. Incoming control URBs either feed MIDI buffering or direct hwdep processing, then resubmit listening. Read/write helpers perform vendor control transactions with polling. Disconnect cancels startup work, stops listening, disconnects PCM and device-private state, and frees the card when closed.

## Dependencies
It depends on USB core APIs, ALSA card/hwdep APIs, Line 6 MIDI/capture/playback headers, kfifo, wait queues, and device-specific callers.

## Integration points
Family drivers call `line6_probe()` with properties and private init callbacks. `midi.c` handles raw MIDI when `LINE6_CAP_CONTROL_MIDI` is set. `pcm.c` handles PCM devices after private init.

## Risks
Receive handling assumes `line6midi` exists when control MIDI is enabled. Async raw sends keep pointers to caller-provided buffers, so lifetime expectations matter. hwdep FIFO overflow is noted but not signaled.

## Test/build signals
Runtime logs include device found/attached/disconnected, listen start failures, control endpoint validation errors, and read/write retry failures. Build signals include exported symbol linkage for family modules.
