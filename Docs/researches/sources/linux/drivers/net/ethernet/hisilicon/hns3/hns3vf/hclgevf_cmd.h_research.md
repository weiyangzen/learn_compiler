# Research: sources/linux/drivers/net/ethernet/hisilicon/hns3/hns3vf/hclgevf_cmd.h

## Purpose

`hclgevf_cmd.h` defines VF-side command queue constants, descriptor payload structures, register offsets, and command helper prototypes for the HNS3 VF driver. It describes how a VF maps TQPs, vector chains, queue resources, GRO/link status, queue enablement, TX queue pointers, reset readiness, command queue depth, and device specifications.

## Important APIs and Data Structures

- Command queue bits: `HCLGEVF_CMDQ_RX_INVLD_B`, `HCLGEVF_CMDQ_RX_OUTVLD_B`, and `HCLGEVF_SYNC_RX_RING_HEAD_EN_B`.
- TQP register constants: base offset, per-TQP size, extended offset, and max TQP size for device v2.
- `struct hclgevf_tqp_map` maps absolute PF TQP ids to VF virtual queue ids and distinguishes PF/VF TQP ownership with bit flags.
- `enum hclgevf_int_type` and `struct hclgevf_ctrl_vector_chain` encode TX/RX/event interrupt vector chain programming.
- `struct hclgevf_query_res_cmd` reports TQP count, MSI-X offsets, RoCE offsets, and vector count.
- `struct hclgevf_cfg_gro_status_cmd`, `struct hclgevf_link_status_cmd`, `struct hclgevf_cfg_com_tqp_queue_cmd`, and `struct hclgevf_cfg_tx_queue_pointer_cmd` define common VF command payloads.
- Reset and command queue constants include `HCLGEVF_NIC_SW_RST_RDY`, `HCLGEVF_NIC_CMQ_DESC_NUM`, and descriptor count shift.
- `hclgevf_cmd_setup_basic_desc()` aliases the common descriptor setup helper.
- `hclgevf_dev_specs_0_cmd` and `_1_cmd` expose firmware-reported VF limits such as MAC table entries, management entries, RSS indirection/key size, max interrupt moderation, max non-TSO BDs, max frame size, and max interrupt GL.
- Public prototypes: `hclgevf_cmd_send()` and `hclgevf_arq_init()`.

## Control Flow

This header has no executable control flow. It defines descriptor overlays and constants used by VF command queue implementation and VF initialization. Command senders allocate/fill `struct hclge_desc`, call `hclgevf_cmd_setup_basic_desc()`, overlay one of these payloads on descriptor data, then call `hclgevf_cmd_send()`.

## Dependencies

- Linux MMIO and type headers.
- Local headers `hnae3.h` and `hclge_comm_cmd.h`.
- Forward declarations for `struct hclgevf_hw` and `struct hclgevf_dev`.
- Shared HCLGE descriptor format and common command setup helpers.

## Integration Points

- VF probe and resource discovery use query-resource and device-spec command payloads.
- VF queue setup uses TQP map, queue enable, and TX pointer payloads.
- VF interrupt setup uses vector-chain payloads and interrupt type/id bit fields.
- VF reset handling uses reset-ready bits and ARQ initialization.
- PF mailbox/register protocols must remain compatible with the VF structures and bit encodings.

## Risks

- All structures are firmware ABI overlays; field order, size, endian annotations, and reserved bytes must not drift.
- Bit masks for TQP id/type and vector counts constrain maximum representable resources; callers must validate before packing.
- The basic descriptor setup macro hides the shared command implementation, so any common command API change affects VF command users.
- Device-spec fields feed allocation limits; incorrect interpretation can lead to queue, RSS, interrupt moderation, or frame-size misconfiguration.

## Test and Build Signals

- Build should confirm VF command implementation prototypes and shared command descriptor definitions match.
- Runtime signals include successful VF resource query, device spec query, queue enablement, vector mapping, GRO configuration, link status query, reset readiness, and ARQ initialization.
- Negative tests should cover resource values near mask limits and failed command sends.
