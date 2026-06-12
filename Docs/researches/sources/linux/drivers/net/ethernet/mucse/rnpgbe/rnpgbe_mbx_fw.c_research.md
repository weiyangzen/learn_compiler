# Research: sources/linux/drivers/net/ethernet/mucse/rnpgbe/rnpgbe_mbx_fw.c

## Purpose

`rnpgbe_mbx_fw.c` implements structured firmware commands on top of the low-level Mucse mailbox transport. It sends command requests, waits for matching replies when required, synchronizes firmware identity, sends power state notifications, requests hardware reset, and obtains MAC addresses.

## Important APIs/data structures

- `mucse_fw_send_cmd_wait_resp()` is the shared request/response helper using `struct mbx_fw_cmd_req` and `struct mbx_fw_cmd_reply`.
- `mucse_mbx_sync_fw()` retries `GET_HW_INFO` and stores `hw->pfvfnum`.
- `mucse_mbx_powerup()` sends `POWER_UP` with a status payload and waits only for mailbox acknowledgment.
- `mucse_mbx_reset_hw()` sends `RESET_HW` and waits for a reply.
- `mucse_mbx_get_macaddr()` sends `GET_MAC_ADDRESS` and copies the returned port MAC into the caller buffer.

## Control flow

- Request/response commands lock `hw->mbx.lock`, write the request and wait for firmware ack, then poll/read replies until opcode matches or retry count expires.
- Sync calls `GET_HW_INFO` up to three timeout retries and extracts the low 8 bits of firmware `pfnum`.
- Power-up/power-down command builds a payload with all-ones version and boolean status, sends it, and unlocks after ack without reading a data reply.
- MAC retrieval builds a port mask and PF/VF number, waits for a reply, checks that the requested port bit is present, then copies six bytes from the returned eight-byte slot.

## Dependencies

- Depends on `rnpgbe_mbx.h` low-level mailbox APIs.
- Depends on firmware ABI structures and opcodes in `rnpgbe_mbx_fw.h`.
- Uses Linux endian conversion, bitfield helpers, and Ethernet address length constants.

## Integration points

- Called by `rnpgbe_main.c` during probe for firmware power-up, sync, reset, and MAC setup.
- Called by `rnpgbe_chip.c` through wrapper functions for reset, notification, and permanent MAC retrieval.
- Shares mailbox serialization through `hw->mbx.lock`.

## Risks

- `mucse_fw_send_cmd_wait_resp()` retries only a small number of mismatched replies; out-of-order firmware traffic can cause timeouts.
- `reply->opcode` and `req->opcode` are little-endian fields; direct comparison works only because both are stored in the same endian representation.
- Power-up sends no response read, so firmware-side command errors after ack are not observed.
- MAC copy assumes returned `port` index is within the fixed four-entry reply array.

## Test/build signals

- Probe should pass firmware sync, reset, and MAC retrieval on supported devices.
- Timeout and error-code paths should return negative errno values that callers log.
- Firmware ABI tests should verify command lengths, opcodes, port masks, and endian conversions against firmware expectations.
