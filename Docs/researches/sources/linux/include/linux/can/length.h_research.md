# Research: sources/linux/include/linux/can/length.h

## Purpose
Defines CAN and CAN FD frame bit-length constants, wire-length calculation macros, DLC conversion helpers, and SKB frame-length API.

## Important APIs/Data Structures
Constants describe header, CRC, footer, and intermission bit counts for standard and extended Classical CAN and CAN FD frames. Macros include `can_bitstuffing_len()`, `can_frame_bits()`, `can_frame_bytes()`, `CAN_FRAME_LEN_MAX`, `CANFD_FRAME_LEN_MAX`, and `can_cc_dlc2len()`. Functions convert CAN FD DLC/length and compute SKB frame length.

## Control Flow
Macros calculate worst- or best-case bit counts by composing header, payload, CRC, footer, optional bitstuffing, and optional intermission. Inline Classical CAN helpers preserve raw DLC when `CAN_CTRLMODE_CC_LEN8_DLC` applies.

## Dependencies
Includes bits, CAN, CAN netlink, and math headers.

## Integration Points
Used by CAN drivers, bitrate/load calculations, frame accounting, and SKB validation.

## Risks
Macros do not sanitize `data_len`; callers must pass valid frame lengths. Bitstuffing calculations intentionally model worst case and may not match observed bus length.

## Test/Build Signals
Tests should cover standard/extended, Classical/FD, payload boundaries, raw DLC 8..15 handling, and SKB frame-length calculation.
