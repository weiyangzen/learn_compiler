# Research: sources/linux/include/drm/bridge/mhl.h

## Purpose
This header is a protocol definition file for Mobile High-Definition Link. It defines device capability/status register indexes, interrupt and MSC command values, remote-control message codes, burst IDs, packed burst payloads, and MHL3 infoframe metadata used by MHL bridge drivers.

## Important APIs/data structures
- Device capability enums define `MHL_DCAP_*` and `MHL_XDC_*` register indexes plus sizes.
- Status register enums/macros define `MHL_DST_*`, `MHL_XDS_*`, and offset helpers such as `MHL_DST_REG()` and `MHL_XDS_REG()`.
- Interrupt macros define register offsets and bit meanings for remote-change and device-change interrupts.
- MSC command enums define command bytes such as `MHL_WRITE_STAT`, `MHL_SET_INT`, `MHL_READ_DEVCAP_REG`, `MHL_MSC_MSG`, and `MHL_WRITE_BURST`.
- Message enums/macros define RCP/RAPK/RCPE, RAP/RAPK, RBP, UCP, USB/HID attention, and BIST commands/status codes.
- `enum mhl_burst_id` lists write-burst payload types.
- Packed structures model burst payloads: `mhl_burst_blk_rcv_buffer_info`, `mhl3_burst_header`, `mhl_burst_bits_per_pixel_fmt`, `mhl_burst_emsc_support`, and `mhl_burst_audio_descr`.
- `struct mhl3_infoframe` models MHL3 vendor infoframe state with video format, 3D format, separate-audio flag, HEV format, and AV delay.

## Control flow
This header does not implement control flow. It supplies constants that an MHL state machine uses to read capabilities, update status registers, process interrupts, send MSC commands, handle RCP/RAP/UCP responses, exchange write bursts, and prepare MHL3 infoframes.

## Dependencies
It includes `<linux/types.h>` for fixed-width integer and endian types. Packed payloads use `__be16`, `__le16`, `u8`, and `__packed`, so consumers must preserve protocol byte order.

## Integration points
MHL bridge drivers use these definitions when translating CBUS/MSC transactions into DRM hotplug, EDID, link-mode, remote-control, and infoframe behavior. HDMI/MHL transmitter implementations also use the video/audio capability flags when advertising or selecting modes.

## Risks
The file contains many protocol bit fields with similar names and offsets; using the wrong register space or endian layout can silently corrupt transactions. Flexible array payloads require careful allocation sizing. The macro `MHL_DCAP_FEATURE_UCP_SEND_SUPPOR` appears misspelled, so callers must use the exact exported name. Packed protocol structs should not be directly extended.

## Test/build signals
Build signals are consumers compiling with the protocol names and packed layouts. Runtime signals include successful capability reads, correct HPD/link-mode status handling, recognized MSC ACK/NACK/ABORT behavior, valid write-burst checksums, and correct MHL3 infoframe generation.
