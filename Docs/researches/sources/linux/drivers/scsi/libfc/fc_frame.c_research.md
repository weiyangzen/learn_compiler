# Research: sources/linux/drivers/scsi/libfc/fc_frame.c

## Purpose

`fc_frame.c` provides small, shared frame-buffer primitives for libfc. It validates Fibre Channel frame CRCs and allocates transmit `fc_frame` objects backed by sk_buffs with the correct FC headroom, tailroom, header space, and payload alignment.

## Important APIs/data structures

- `fc_frame_crc_check()` recomputes the FC CRC over a linear frame, clears `FCPHF_CRC_UNCHECKED`, and returns the XOR error value against the stored CRC.
- `_fc_frame_alloc()` allocates an sk_buff fclone, reserves network and FC headroom, initializes it as an `fc_frame`, and sizes it for an FC header plus an already 4-byte-aligned payload.
- `fc_frame_alloc_fill()` allocates enough space for payload plus FC fill bytes, zeroes the fill, then trims the visible skb length back to the original payload plus header.
- Core data structures are `struct fc_frame`, the embedded `struct sk_buff`, `struct fc_frame_header`, and frame metadata accessed through `fr_*` helpers.

## Control flow

CRC checking asserts that the frame is linear, rounds frame length up to include FC fill bytes, computes `~crc32(~0, header, rounded_len)`, and compares that value with `fr_crc(fp)`. Allocation starts from a payload length, adds the FC header, reserves `NET_SKB_PAD + FC_FRAME_HEADROOM`, initializes frame metadata, then appends the full allocated length with `skb_put()`. The fill-aware allocator calculates the 4-byte pad needed for the requested payload, calls `_fc_frame_alloc()`, zeroes the pad area after the requested payload, and trims the skb so normal callers see only their requested payload length.

## Dependencies

The file depends on Linux sk_buff allocation, fclone support, CRC32, GFP atomic allocation, and `<scsi/fc_frame.h>` helpers. It is intentionally independent of the larger lport/rport/FCP state machines except for the `fc_lport *` argument accepted by `fc_frame_alloc_fill()`, which is unused here but matches public helper shape.

## Integration points

Frame allocation is consumed throughout libfc by FCP command/data paths, ELS/CT senders, local-port login, remote-port login, BSG passthrough, and reply helpers in `fc_libfc.c`. CRC checking is used by FCP receive code when lower layers mark data frames as unchecked.

## Risks

`_fc_frame_alloc()` warns if callers request non-4-byte-aligned payloads; callers that need odd payloads should use `fc_frame_alloc_fill()` or otherwise handle FC fill. `fc_frame_crc_check()` assumes a linear frame and only returns an error mask, leaving policy to callers. Allocation uses `GFP_ATOMIC`, so failure handling in callers is important during interrupt or softirq receive/send paths.

## Test/build signals

Build signals are exported symbols `_fc_frame_alloc`, `fc_frame_alloc_fill`, and `fc_frame_crc_check` resolving for libfc users. Runtime signals include successful frame allocation under FCP/ELS traffic, absence of alignment warnings for normal callers, correct CRC error accounting in FCP receive paths, and no skb length/headroom corruption during header fill and send.
