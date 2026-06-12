# Research: sources/linux/drivers/net/ethernet/marvell/octeon_ep/octep_pfvf_mbox.c

## Purpose
This file implements the PF side of the PF/VF mailbox protocol. It accepts commands from VFs, negotiates mailbox versions, forwards VF requests to firmware through the PF control-net mailbox, returns single-word or fragmented responses, and sends PF-to-VF notifications such as link status changes.

## Important APIs/Data Structures
Public APIs are `octep_setup_pfvf_mbox()`, `octep_delete_pfvf_mbox()`, `octep_pfvf_mbox_work()`, and `octep_pfvf_notify()`. Important state lives in `struct octep_mbox`, `struct octep_pfvf_info`, and `union octep_pfvf_mbox_word`. `pfvf_cmd_versions[]` gates newer commands against the VF-negotiated version. Helper handlers implement version, link status, RX state, MTU, MAC, device remove, firmware info, offload, link info, and stats commands.

## Control Flow
Setup allocates one mailbox object per active VF at the VF start ring, initializes a mutex and work item, and asks chip ops to assign MMIO register pointers. A mailbox interrupt schedules `octep_pfvf_mbox_work()`, which reads the VF-to-PF data register, switches on opcode, populates a response word, and writes it back. Bulk data commands first return total byte length, then subsequent fragment requests copy six bytes per response from `mbox->config_data`.

## Dependencies
The file depends on MMIO `readq()`/`writeq()`, mutexes, workqueues, and PCI device logging. Internal dependencies are PF config, main device state, PF/VF mailbox definitions, and `octep_ctrl_net_*()` APIs for firmware-mediated state changes.

## Integration Points
It is wired by `octep_probe()` through `octep_setup_pfvf_mbox()` and by non-IOQ interrupt handling through chip-specific mailbox interrupt callbacks. VF driver commands in `octep_vf_mbox.c` must match the union layout and opcode semantics. PF control-net notifications are translated by `octep_pfvf_notify()` into VF mailbox notifications.

## Risks
The protocol uses packed bitfields in a 64-bit MMIO word, so endian/layout assumptions matter across PF and VF. Fragmented bulk reads reuse per-mailbox buffers and indexes under a mutex; missed resets can corrupt the next bulk response. Version gating only applies to notifications and VF send side, so PF handlers must remain compatible with negotiated versions. VF-to-ring mapping assumes mailbox ring equals `vf_id * max_rings_per_vf`.

## Test/Build Signals
Build signals include matching enum and union definitions with the VF mailbox header. Runtime signals include version negotiation logs, VF MAC policy enforcement, successful firmware control calls, fragmented `GET_LINK_INFO`/`GET_STATS` reads from a VF, and link notification delivery.
