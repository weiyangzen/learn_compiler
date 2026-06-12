# Research: sources/linux/drivers/net/ethernet/intel/igbvf/mbx.c

## Purpose
This file implements the VF-side mailbox transport used by `igbvf` to communicate with the physical-function driver. It handles polling for PF messages and acknowledgments, read-to-clear mailbox status bits, mailbox ownership acquisition, direct mailbox memory reads/writes, posted request/response helpers, reset detection, and initialization of mailbox operations.

## Important APIs/Data Structures
The exported function is `e1000_init_mbx_params_vf`, which initializes `struct e1000_mbx_info` with operation callbacks, size, delay, timeout, and stats. Internal helpers include `e1000_poll_for_msg`, `e1000_poll_for_ack`, `e1000_read_posted_mbx`, `e1000_write_posted_mbx`, `e1000_read_v2p_mailbox`, `e1000_check_for_msg_vf`, `e1000_check_for_ack_vf`, `e1000_check_for_rst_vf`, `e1000_obtain_mbx_lock_vf`, `e1000_write_mbx_vf`, and `e1000_read_mbx_vf`.

The file uses `hw->dev_spec.vf.v2p_mailbox` to preserve read-to-clear bits and `hw->mbx.stats` to count messages, ACKs, requests, and resets. Mailbox memory is accessed through `V2PMAILBOX(0)` and `VMBMEM(0)` register macros.

## Control Flow
Posted writes first call the raw write operation, then poll for PF acknowledgment. Posted reads poll for a PF message, then call the raw read operation. Polling decrements `mbx->timeout` using `udelay(mbx->usec_delay)` and permanently sets timeout to zero on exhaustion until reset reinitializes it.

Raw VF writes assert the mailbox lock, acquire hardware ownership by setting `E1000_V2PMAILBOX_VFU`, clear stale ACK/message indications, copy caller words to mailbox memory, increment Tx stats, then writes `E1000_V2PMAILBOX_REQ` to release ownership and interrupt the PF. Raw reads similarly acquire ownership, copy words from mailbox memory, acknowledge with `E1000_V2PMAILBOX_ACK`, and increment Rx stats.

## Dependencies
The file depends on `mbx.h` for mailbox bit definitions and message sizes, `vf.h` for `struct e1000_hw`, mailbox structures, and register access macros, plus kernel delay and lockdep support. Correct callers must hold `hw->mbx_lock` for raw read/write operations.

## Integration Points
`vf.c` uses posted mailbox operations for VF reset, MAC address programming, multicast hash programming, VLAN filter changes, receive length changes, and unicast filter updates. `netdev.c` serializes those higher-level operations with `spin_lock_bh(&hw->mbx_lock)`. Link checks also use mailbox reset/message status to decide whether PF communication is healthy.

## Risks
Mailbox timeout state is sticky: once polling exhausts, future posted messages fail until reset restores `mbx->timeout`. Read-to-clear bits must be cached correctly or PF reset/message events can be lost. Ownership acquisition has a fixed retry loop and can fail under PF/VF races. Raw operations assert the mailbox lock, so callers that miss locking can race and also trip lockdep.

## Test/Build Signals
Build signals are callback type compatibility with `struct e1000_mbx_operations`. Runtime validation includes VF reset negotiation, PF-assigned MAC receipt, VLAN add/remove, multicast list updates, PF reset detection, and recovery after mailbox timeout or PF reload.
