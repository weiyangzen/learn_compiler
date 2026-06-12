# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_sbq_cmd.h

## Purpose

This header defines the Sideband Queue command ABI shared by ice software and firmware. It provides sideband queue opcodes, descriptor layouts, target device identifiers, message opcodes, message flags, request/completion payload structures, and the internal input structure used by driver helpers to read and write sideband-accessible devices.

## Important APIs/Data Structures

- `enum ice_sbq_opc` defines sideband queue admin command opcodes for neighboring device requests and events.
- `struct ice_sbq_cmd_desc` describes an indirect, non-posted sideband command descriptor with flags, opcode, data length, firmware return value, opaque cookie, command/completion length, and DMA address fields.
- `struct ice_sbq_evt_desc` describes a sideband event descriptor with the standard header and 24 bytes of inline event data.
- `enum ice_sbq_dev_id` identifies sideband destinations such as PHY 0, CGU, peer PHY 0, and peer CGU.
- `enum ice_sbq_msg_opcode` distinguishes sideband read and write messages.
- `struct ice_sbq_msg_req` and `struct ice_sbq_msg_cmpl` define the wire message payloads used for sideband register requests and completions.
- `struct ice_sbq_msg_input` is the driver's compact internal request form containing destination device, opcode, split message address, and data.

## Control Flow

- Driver code fills an `ice_sbq_msg_input` with a destination device, read/write opcode, low/high register address fields, and optional write data.
- Lower-level sideband helpers translate that input into `ice_sbq_msg_req`, wrap it in `ice_sbq_cmd_desc`, and submit a neighboring device request with opcode `ice_sbq_opc_neigh_dev_req`.
- Firmware processes the non-posted sideband transaction and returns completion state through descriptor fields and an `ice_sbq_msg_cmpl` payload.
- Read operations copy completion `data` back into the caller's input structure; write operations primarily use completion status to report success or failure.
- Event paths can parse `ice_sbq_evt_desc` for asynchronous neighboring-device events.

## Dependencies

- The header relies on Linux fixed-width and endian-aware integer types such as `u8`, `u16`, `u32`, `__le16`, and `__le32`.
- It is consumed by sideband queue implementation code and by hardware modules such as PTP/CGU access that need to reach PHY or CGU registers through firmware-mediated sideband messages.
- Descriptor fields are part of a firmware contract, so their layout, sizes, and little-endian annotations must match firmware expectations exactly.

## Integration Points

- ETH56G PTP helpers use `struct ice_sbq_msg_input`, `enum ice_sbq_dev_id`, and `enum ice_sbq_msg_opcode` to read and write PHY registers.
- CGU-side access can target `ice_sbq_dev_cgu` or `ice_sbq_dev_cgu_peer` using the same descriptor and message structures.
- Admin queue code uses the descriptor definitions when constructing sideband commands and decoding completions/events.
- Firmware-visible opcodes make this header a boundary between the kernel driver and device firmware.

## Risks

- Descriptor layout is ABI-sensitive. Reordering fields, changing sizes, or dropping endian annotations would break communication with firmware.
- The split address fields in `ice_sbq_msg_req` and `ice_sbq_msg_input` require callers to correctly divide register addresses into low and high portions.
- Device IDs distinguish local and peer PHY/CGU targets. Selecting the wrong target can program the wrong physical device on multi-PHY hardware.
- The constants `ICE_SBQ_MSG_FLAGS` and `ICE_SBQ_MSG_SBE_FBE` encode protocol bits; changing them without firmware coordination would make transactions fail or behave unpredictably.

## Test/Build Signals

- Build signal: code that constructs sideband queue descriptors should compile with these definitions and preserve expected structure sizes.
- Runtime signal: sideband register reads should return expected PHY or CGU values, and writes should complete without firmware command errors.
- PTP signal: ETH56G PTP initialization and timestamp paths depend on successful sideband queue transactions to PHY registers.
- Negative signal: failures commonly surface as sideband/admin queue errors in callers such as PTP register access, so repeated read/write failures indicate descriptor, target-device, or address-splitting problems.
