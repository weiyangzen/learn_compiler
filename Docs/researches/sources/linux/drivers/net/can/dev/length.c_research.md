# Research: sources/linux/drivers/net/can/dev/length.c

## Purpose
`length.c` provides generic CAN data length and frame length conversion helpers. It maps CAN FD DLC values to payload lengths, payload lengths back to DLC, and estimates a frame's transmitted byte length for queue accounting.

## Important APIs/data structures
- Exports `can_fd_dlc2len()`, `can_fd_len2dlc()`, and `can_skb_get_frame_len()`.
- Uses static lookup tables for DLC-to-length and length-to-DLC conversion.
- `can_skb_get_frame_len()` inspects CAN, CAN FD, RTR, and EFF state to call `can_frame_bytes()`.

## Control flow
DLC conversion is table-driven. Frame length estimation sanitizes the payload length depending on SKB type, treats classical RTR frames as zero payload, and returns a rough byte count that intentionally ignores bit stuffing.

## Dependencies
- Includes `linux/can/dev.h` for CAN frame helpers and limits.
- Used by SKB echo helpers and drivers needing byte queue limits or stats.

## Integration points
- `skb.c` uses frame length metadata during echo completion.
- CTU base uses `can_fd_len2dlc()` when encoding TX CAN FD frames.

## Risks
- Frame byte calculation is deliberately approximate; it is intended for BQL-style accounting, not exact bus load.
- Length-to-DLC clamps values above `CANFD_MAX_DLEN` to max DLC.
- CAN FD BRS mixed bitrate is not fully modeled in the rough frame length estimate.

## Test/build signals
- Build with `CONFIG_CAN_NETLINK` includes this helper.
- Tests should validate all standard CAN FD DLC mappings, invalid oversize length clamping, RTR zero-payload accounting, and CAN/CAN FD SKB frame length estimates.
