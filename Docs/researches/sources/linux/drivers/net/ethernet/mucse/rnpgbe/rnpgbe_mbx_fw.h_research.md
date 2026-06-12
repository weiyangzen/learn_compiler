# Research: sources/linux/drivers/net/ethernet/mucse/rnpgbe/rnpgbe_mbx_fw.h

## Purpose

`rnpgbe_mbx_fw.h` defines the firmware mailbox ABI for Mucse adapters: command opcodes, request and reply packet layouts, hardware-info payload, MAC-address payload, and prototypes for firmware command helpers.

## Important APIs/data structures

- `MUCSE_MBX_REQ_HDR_LEN` defines the 24-byte request header length.
- `enum MUCSE_FW_CMD` contains `GET_HW_INFO`, `GET_MAC_ADDRESS`, `RESET_HW`, and `POWER_UP`.
- `struct mucse_hw_info` is the packed firmware hardware-info payload.
- `struct mbx_fw_cmd_req` is the packed request header plus union payload.
- `struct mbx_fw_cmd_reply` is the packed reply header plus union payload.
- Prototypes expose firmware sync, powerup, reset, and MAC-address commands.

## Control flow

- This header has no runtime flow.
- `rnpgbe_mbx_fw.c` fills these packed structures, sends them through `rnpgbe_mbx.c`, and interprets replies.
- `rnpgbe_chip.c` and `rnpgbe_main.c` use the declared helper APIs.

## Dependencies

- Includes Linux types and `rnpgbe.h`.
- Uses little-endian integer types because firmware command fields are serialized in little-endian format.
- Structure packing is part of the firmware ABI and must match firmware exactly.

## Integration points

- Defines the contract between the Linux driver and Mucse firmware.
- Connects probe-time operations to firmware services for hardware identity, reset, power state, and permanent MAC address.

## Risks

- Packed layout changes would break firmware compatibility.
- `MUCSE_MBX_REQ_HDR_LEN` must stay consistent with the fields before the request union.
- The MAC reply has four address slots and eight bytes per slot; callers must use valid port indices and copy only `ETH_ALEN`.
- Firmware error codes are only a 16-bit field and are collapsed to generic `-EIO` in current command handling.

## Test/build signals

- Compile-time structure users should build without padding or type mismatches.
- Runtime validation requires firmware accepting the opcodes and returning expected datalen/opcode/error fields.
- ABI tests should compare `sizeof()` and field offsets with firmware documentation or firmware-side headers.
