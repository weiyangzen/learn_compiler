# Research: sources/linux/drivers/net/ethernet/intel/ixgbe/ixgbe_mbx.c

## Purpose
`ixgbe_mbx.c` implements the PF-side mailbox transport used by ixgbe SR-IOV control paths. It wraps the mailbox operation table in small public helpers, implements polling helpers for posted reads/writes, and provides the generic PF mailbox backend that reads and writes VF mailbox memory, checks VF interrupt bits, tracks mailbox statistics, and initializes PF mailbox limits.

## Important APIs and Data Structures
- `ixgbe_read_mbx`, `ixgbe_write_mbx`, `ixgbe_check_for_msg`, `ixgbe_check_for_ack`, and `ixgbe_check_for_rst` are thin dispatchers through `hw->mbx.ops`; they enforce basic size and operation-table checks.
- `ixgbe_read_posted_mbx` and `ixgbe_write_posted_mbx` combine mailbox I/O with polling for message or ACK completion using `mbx->timeout` and `mbx->usec_delay`.
- `ixgbe_check_for_msg_pf`, `ixgbe_check_for_ack_pf`, and `ixgbe_check_for_rst_pf` consume hardware interrupt/reset bits and increment `hw->mbx.stats`.
- `ixgbe_write_mbx_pf` and `ixgbe_read_mbx_pf` lock the mailbox via `IXGBE_PFMAILBOX_PFU`, transfer words through `IXGBE_PFMBMEM(vf)`, and notify/release through `IXGBE_PFMAILBOX_STS` or `IXGBE_PFMAILBOX_ACK`.
- `ixgbe_init_mbx_params_pf` sets mailbox size, timeout defaults, and zeroed stats for SR-IOV-capable MACs.
- `mbx_ops_generic` exposes the PF implementation as an `ixgbe_mbx_operations` table.

## Control Flow
The public wrappers first validate `hw->mbx.ops`, clamp or reject oversized messages, then dispatch to the selected mailbox backend. The PF backend obtains mailbox ownership before each data transfer, clears stale message/ACK bits before writes, copies up to the requested word count, and writes the status or ACK bit to notify the VF. Event checks read `IXGBE_MBVFICR(index)`, clear matched bits by writing the same mask back, and return `0` only when a relevant VF bit was present. Reset checks are MAC-specific: 82599 reads `IXGBE_VFLRE`, while X540/X550/X550EM/e610 use `IXGBE_VFLREC`; matched reset bits are cleared through `IXGBE_VFLREC`.

## Dependencies
This file depends on `ixgbe.h` for `struct ixgbe_hw`, register access macros, MAC type enums, and mailbox state, plus `ixgbe_mbx.h` for mailbox constants and operation definitions. It uses Linux delay and PCI headers for polling and build context. The actual callers are outside this file, especially SR-IOV message handling in `ixgbe_sriov.c`.

## Integration Points
The operation table is installed into `hw->mbx.ops` by the broader hardware initialization path. `ixgbe_sriov.c` uses the public read/write/check helpers to process VF reset, request, and ACK events. `ixgbe_mbx.h` defines the mailbox message protocol consumed by both the PF-side dispatcher and VF drivers.

## Risks
- `ixgbe_read_mbx` silently clamps reads larger than `mbx->size`, while writes reject oversized buffers; callers must understand this asymmetry.
- PF/VF coordination relies on hardware ownership bits and posted writes; missing flushes or incorrect ordering would create races or stale mailbox contents.
- `ixgbe_init_mbx_params_pf` sets timeout and delay to zero, so posted operations fail unless another initialization path supplies nonzero values.
- Reset-bit handling has MAC-specific register differences; adding a MAC without updating the switch can hide VF reset events.

## Test and Build Signals
The strongest build signal is compiling ixgbe with `CONFIG_PCI_IOV`, because `ixgbe_init_mbx_params_pf` is conditional. Runtime signals include successful VF mailbox negotiation, VF reset ACK/NACK responses, nonzero mailbox stats, and absence of mailbox timeout or `-EIO` paths during SR-IOV VF driver load/unload.
