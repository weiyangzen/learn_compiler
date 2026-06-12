# Research: sources/linux/drivers/media/test-drivers/vivid/vivid-vbi-gen.h

## Purpose
`vivid-vbi-gen.h` defines the VBI generator state structure and declares raw/sliced VBI generation functions.

## Important APIs/Data Structures
`struct vivid_vbi_gen_data` contains `struct v4l2_sliced_vbi_data data[25]` and a 16-byte `time_of_day_packet`. APIs are `vivid_vbi_gen_sliced()` and `vivid_vbi_gen_raw()`.

## Control Flow
Capture code fills `vivid_vbi_gen_data` with sliced entries, may modify some entries for loopback, and optionally converts them into raw VBI samples.

## Dependencies
It assumes V4L2 sliced/raw VBI types and `bool` are available from includers.

## Integration Points
Included by VBI capture and VBI generator implementation. The state structure is embedded in `struct vivid_dev`.

## Risks
The fixed 25-entry array must be large enough for all generated 625/525 services. Expanding generated services requires careful size review.

## Test/Build Signals
Build detects type visibility issues. Runtime validation is successful sliced-to-raw generation for both standards.
