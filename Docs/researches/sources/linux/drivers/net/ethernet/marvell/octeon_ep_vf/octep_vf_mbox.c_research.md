# Research: sources/linux/drivers/net/ethernet/marvell/octeon_ep_vf/octep_vf_mbox.c

## Purpose
This file implements the VF side of the PF/VF mailbox protocol. It sets up mailbox MMIO registers, negotiates protocol version with the PF, sends command words, reads fragmented PF responses, handles PF notifications, and wraps common VF operations such as MTU, MAC, link, firmware info, RX state, device remove, and offload updates.

## Important APIs/Data Structures
Public APIs include `octep_vf_setup_mbox()`, `octep_vf_delete_mbox()`, `octep_vf_mbox_version_check()`, `octep_vf_mbox_work()`, `octep_vf_mbox_send_cmd()`, `octep_vf_mbox_bulk_read()`, and operation wrappers for MTU, MAC, RX state, link status, device remove, firmware info, and offloads. Important structures are `struct octep_vf_mbox`, `struct octep_vf_mbox_data`, `union octep_pfvf_mbox_word`, and `pfvf_cmd_versions[]`.

## Control Flow
Setup allocates a mailbox, initializes its lock and work item, calls chip ops to assign registers, and defaults negotiated version to current. Commands are serialized by `mbox->lock`, version-gated, written to `mbox_write_reg`, and polled until PF overwrites the same register with a response. Bulk reads send an initial request to get size, then repeated fragment requests to copy six bytes at a time. PF notifications are read from `mbox_read_reg` by workqueue and currently update carrier on link-status notifications.

## Dependencies
It depends on Linux PCI/netdevice/vmalloc, mutex, workqueue, `usleep_range()`, MMIO, and VF config/main headers. It must match the PF mailbox ABI in `octep_pfvf_mbox.h`.

## Integration Points
`octep_vf_probe()` sets up the mailbox, performs version negotiation, and fetches firmware info before feature setup. VF netdev ops call mailbox wrappers for MAC, MTU, feature, link, and RX state changes. Ettool stats/link calls use `octep_vf_mbox_bulk_read()`.

## Risks
Command completion is detected by comparing register value to the sent command; repeated identical response values or concurrent PF notifications must not alias command state. The polling loop can wait up to about eight seconds per command. `octep_vf_mbox_set_offloads()` checks `rsp.s_link_state.type` instead of `rsp.s_offloads.type`, which is likely harmless only because `type` shares bit position across views. Bulk read buffer size is fixed at 320 bytes and must exceed PF response sizes.

## Test/Build Signals
Build signals include ABI compatibility with PF mailbox definitions. Runtime signals include successful version negotiation, firmware info retrieval, MAC/MTU/link commands, ethtool bulk stats/link reads, link notification carrier changes, and timeout/NACK logs when PF communication fails.
