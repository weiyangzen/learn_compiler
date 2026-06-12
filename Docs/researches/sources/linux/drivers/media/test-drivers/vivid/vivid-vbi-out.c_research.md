# Research: sources/linux/drivers/media/test-drivers/vivid/vivid-vbi-out.c

## Purpose
`vivid-vbi-out.c` implements raw and sliced VBI output support. It owns output queue operations, format ioctls, and extraction of outgoing sliced CC/WSS data for capture loopback.

## Important APIs/Data Structures
Exports include `vivid_vbi_out_qops`, raw/sliced output format ioctls, and `vivid_sliced_vbi_out_process()`. It uses `struct v4l2_vbi_format`, `struct v4l2_sliced_vbi_format`, `struct v4l2_sliced_vbi_data`, vb2 buffers, and VBI output state fields in `struct vivid_dev`.

## Control Flow
Queue setup/prepare validate S-Video output and buffer sizes for raw or sliced VBI. Queued buffers enter `vbi_out_active`. Streaming starts/stops the shared output thread and clears remembered loopback data on stop. Format setters switch the queue type between raw and sliced output and update the selected service set. Processing walks queued sliced entries and records valid 525 closed-caption or 625 WSS bytes for capture-side loopback.

## Dependencies
It depends on vivid core, output kthread API, VBI output header, VBI capture helper `vivid_fill_service_lines()`, vb2, and V4L2 VBI constants.

## Integration Points
The output kthread calls `vivid_sliced_vbi_out_process()` before completing sliced VBI buffers. Capture VBI generation reads `vbi_out_have_cc`, `vbi_out_cc`, `vbi_out_have_wss`, and `vbi_out_wss`.

## Risks
Changing `vbi_out_dev.queue->type` in format setters must not race with active queues; busy checks are critical. Raw output uses `dev->vbi_cap_interlaced` for flags, which couples output format reporting to capture-side control state. Payload length controls how many sliced entries are parsed, so bad payload sizes can silently truncate.

## Test/Build Signals
Runtime checks include raw/sliced output format switching, busy-queue rejection, CC/WSS loopback into capture, stop clearing loopback state, and buffer-size validation for 525/625 standards.
