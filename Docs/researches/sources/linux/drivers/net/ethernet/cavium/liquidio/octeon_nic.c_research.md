# Research: sources/linux/drivers/net/ethernet/cavium/liquidio/octeon_nic.c

## Purpose

This file implements LiquidIO NIC command submission helpers. It converts netdev data packets and control commands into Octeon instruction/soft-command submissions and waits for firmware control responses when required.

## Important APIs/Data Structures

- `octeon_alloc_soft_command_resp()` clones a prebuilt 64-byte instruction into a soft command and adds response DMA/status fields.
- `octnet_send_nic_data_pkt()` sends a packet command through an IQ, optionally deferring the doorbell when `xmit_more` is set.
- `octnic_alloc_ctrl_pkt_sc()` builds a soft command from `struct octnic_ctrl_pkt`, including command payload, optional UDD words, and completion state.
- `octnet_send_nic_ctrl_pkt()` serializes and sends firmware NIC control commands, then waits for completion unless the command is intentionally asynchronous.

## Control Flow

- Data Tx calls `octnet_send_nic_data_pkt()`, which maps `xmit_more` to doorbell behavior and delegates to `octeon_send_command()`.
- Control submission takes `cmd_resp_wqlock`, rejects most commands while the driver is offline, allocates a soft command, prepares it with `OPCODE_NIC/OPCODE_NIC_CMD`, and posts it with `octeon_send_soft_command()`.
- Some control commands that are called while locks are held are treated as fire-and-completion-later by marking `caller_is_done` and returning immediately.
- Normal control commands block in `wait_for_sc_completion_timeout()`, copy `sc_status` back to the control packet, invoke the caller callback, and mark the soft command releasable.

## Dependencies

- Depends on LiquidIO common command formats, IQ/soft-command allocation, response manager, `octeon_device`, and `octeon_main` wait/endian helpers.
- Uses Linux PCI and netdevice logging.
- Chip family checks select O2 (`cmd2`) versus O3/CN23xx (`cmd3`) instruction fields.

## Integration Points

- Linux Tx path sends `struct octnic_data_pkt` through this file into the request manager.
- Netdev configuration, link control, multicast/unicast updates, speed/FEC, and other firmware-mediated operations use `octnet_send_nic_ctrl_pkt()`.
- Response manager completes the soft commands that this file allocates and submits.
- Driver offline state is honored through `oct->cmd_resp_state`.

## Risks

- Control commands are serialized by `cmd_resp_wqlock`; adding sleeping operations while holding it can increase latency or deadlock with callbacks.
- Asynchronous commands rely on response-list cleanup and `caller_is_done`; incorrect command classification can leak or prematurely free soft commands.
- Response length and front-size fields differ between CN23xx and older chips; wrong selection produces malformed firmware commands.
- `octnet_send_nic_ctrl_pkt()` returns `-1` for several failures instead of a precise errno, so callers may have limited diagnostics.

## Test/Build Signals

- Build signal: exported symbols must resolve with request-manager soft-command APIs.
- Runtime signal: firmware control commands complete with `OCTEON_REQUEST_DONE` and callbacks update netdev state.
- Failure signal: "soft command alloc failed", "send failed", offline-command rejection, or soft-command timeout indicates control-path pressure or firmware failure.
