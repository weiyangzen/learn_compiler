# Research: sources/linux/drivers/net/ethernet/intel/igbvf/mbx.h

## Purpose
This header defines the VF/PF mailbox protocol constants for the `igbvf` driver. It covers mailbox ownership/status bits, mailbox memory size, message type flags, timeout defaults, VF command opcodes, PF control opcode, and the mailbox initialization prototype.

## Important APIs/Data Structures
Important constants include `E1000_V2PMAILBOX_REQ`, `ACK`, `VFU`, `PFU`, `PFSTS`, `PFACK`, `RSTI`, `RSTD`, and `E1000_V2PMAILBOX_R2C_BITS`. Message flags are `E1000_VT_MSGTYPE_ACK`, `E1000_VT_MSGTYPE_NACK`, and `E1000_VT_MSGTYPE_CTS`. VF commands include reset, set MAC address, unicast filter clear/add, set multicast, set VLAN, and set large-packet enable. The only declared function is `e1000_init_mbx_params_vf`.

## Control Flow
This file has no executable flow. Its bit fields drive mailbox state transitions in `mbx.c` and command construction/parsing in `vf.c`. VF-originated commands are sent to the PF, and PF-originated replies or control messages are identified with ACK/NACK/CTS bits.

## Dependencies
It includes `vf.h`, which defines `struct e1000_hw`, mailbox operation types, and register access context. The dependency is cyclic at the header level because `vf.h` also includes `mbx.h` after defining mailbox-related structures; include guards keep this safe.

## Integration Points
`mbx.c` uses the ownership/status bits and timeout values. `vf.c` uses the command opcodes and message flags to negotiate reset, MAC filters, VLAN filters, multicast filters, and max receive packet length with the PF. `netdev.c` indirectly depends on these definitions whenever it calls `hw->mac.ops` that communicate through the mailbox.

## Risks
Protocol constants must match PF driver expectations. A mismatched command or ACK/NACK mask can make a valid PF response look like a failure, causing link down, MAC fallback, VLAN rejection, or reset loops. The fixed mailbox size of 16 32-bit words constrains multicast hash batching and command payload formats.

## Test/Build Signals
Build signals include successful compilation of `mbx.c` and `vf.c`. Runtime signals include successful posted mailbox writes and reads, PF ACK/NACK handling, reset completion, MAC address assignment, and correct failure reporting when PF denies a request.
