# Research: sources/linux/drivers/net/ethernet/broadcom/bnx2x/bnx2x_vfpf.h

## Purpose

`bnx2x_vfpf.h` defines the SR-IOV virtual-function to physical-function mailbox ABI for the Broadcom/QLogic bnx2x Ethernet driver. When `CONFIG_BNX2X_SRIOV` is enabled, the header exposes fixed-size TLV request and response layouts, status values, capability bits, queue/filter/RSS/TPA setup fields, and the PF-to-VF bulletin board layout used to exchange asynchronous configuration such as MAC, VLAN, link state, and channel availability. The file is a contract header rather than executable code: correctness depends on stable structure layout and shared interpretation by the VF and PF sides.

## Important APIs and Data Structures

- `struct channel_tlv`, `struct vfpf_first_tlv`, and `struct pfvf_tlv` are the base wire-format headers. VF requests start with a TLV header plus `resp_msg_offset`; PF responses add a `status` byte using `PFVF_STATUS_*`.
- `struct vfpf_acquire_tlv` carries VF identity, OS/capability flags, requested resources via `struct vf_pf_resc_request`, and a DMA address for the bulletin board.
- `struct pfvf_acquire_resp_tlv` returns PF capabilities, firmware version, doorbell size, status-block indexing, hardware status blocks, queue IDs, filter counts, and permanent/current MAC addresses.
- `struct vfpf_init_tlv`, `struct vfpf_setup_q_tlv`, `struct vfpf_q_op_tlv`, `struct vfpf_set_q_filters_tlv`, `struct vfpf_rss_tlv`, and `struct vfpf_tpa_tlv` model the primary mailbox operations for initializing a VF, configuring queues, queue lifecycle operations, MAC/VLAN/multicast/RX-mask programming, RSS, and TPA.
- `union vfpf_tlvs` and `union pfvf_tlvs` force request and response mailbox buffers to be at least `TLV_BUFFER_SIZE` bytes while still giving typed access to each message shape.
- `struct pf_vf_bulletin_content` and `union pf_vf_bulletin` define a 512-byte PF-updated bulletin area with CRC/version/length metadata, a validity bitmap, MAC/VLAN/link fields, and `CHANNEL_DOWN` state.
- `enum channel_tlvs` assigns TLV operation IDs from acquire/init/setup/filter/queue lifecycle through PF-initiated MAC/VLAN changes, RSS/TPA updates, physical port ID, and fast-path HSI support.

## Control Flow

The header implies a VF-driven mailbox sequence. A VF first sends `CHANNEL_TLV_ACQUIRE` with resource requests and a bulletin address, then the PF responds with `pfvf_acquire_resp_tlv` containing allocated hardware status blocks, queues, filter limits, and device capabilities. The VF then sends `CHANNEL_TLV_INIT` with status-block, slow-path queue, and stats addresses. Queue setup follows through `CHANNEL_TLV_SETUP_Q`, with RX and/or TX parameters selected by `VFPF_RXQ_VALID` and `VFPF_TXQ_VALID`, then queue activation/deactivation/teardown use the simple queue operation TLV.

Configuration changes are represented as additional TLVs: queue filters update MAC/VLAN/multicast/RX masks, RSS updates set hash modes and indirection/key material, and TPA updates configure aggregation state. Shutdown uses close and release TLVs. Separately, the PF writes the bulletin board and the VF samples it periodically, validating updates with the CRC and checking the valid bitmap before applying MAC, VLAN, link, or channel-down state.

## Dependencies

This header depends on Linux kernel and bnx2x driver type definitions that are expected to be visible through including translation units, including `u8`, `u16`, `u32`, `aligned_u64`, `ETH_ALEN`, `T_ETH_INDIRECTION_TABLE_SIZE`, and `T_ETH_RSS_KEY`. It is compiled only under `CONFIG_BNX2X_SRIOV`; without that configuration, the include guard remains but the mailbox ABI definitions are omitted.

The structure fields are hardware-facing and DMA-facing: physical addresses are passed as `aligned_u64`, queue IDs and status-block IDs map to device resources, and constants such as `TLV_BUFFER_SIZE`, `PF_VF_BULLETIN_SIZE`, `PFVF_MAX_QUEUES_PER_VF`, and `PFVF_MAX_SBS_PER_VF` define hard mailbox and resource boundaries.

## Integration Points

The direct consumers are the bnx2x SR-IOV PF and VF code paths that marshal and parse VF-PF channel messages, notably code that performs acquire/init/setup/filter/RSS/TPA/close/release operations. Queue setup integrates with the driver's fast-path rings, status blocks, interrupt moderation, statistics collection, VLAN/COS handling, and TPA/GRO capabilities. Filter TLVs integrate with MAC/VLAN/multicast programming and receive-mode management.

The bulletin board integrates asynchronous PF policy decisions with the VF runtime. PF-side code can provide MAC or VLAN assignments, report link state, or disable the channel; VF-side code must read and validate the bulletin before reacting. The `channel_tlvs` values also integrate with dispatcher logic that maps TLV IDs to operation handlers.

## Risks

The primary risk is ABI drift. These layouts are shared between PF and VF contexts and may be interpreted by firmware- or hardware-adjacent code, so changing field order, sizes, padding, enum values, or buffer constants can break mailbox compatibility. Another risk is bounds handling: resource counts and filter counts must not exceed fixed arrays such as `PFVF_MAX_QUEUES_PER_VF`, `PFVF_MAX_SBS_PER_VF`, `PFVF_MAX_FILTERS`, or `PFVF_MAX_MULTICAST_PER_VF`.

DMA address fields and response offsets require careful validation by the implementation that uses this header; malformed VF input could otherwise point PF operations at invalid memory. Bulletin handling depends on CRC/version/length checks because the PF may update the structure while the VF samples it. Capability bits are also compatibility-sensitive: callers must gate RSS, DHC, TPA, VLAN filtering, extended bulletin, and HSI behavior on the negotiated bits rather than assuming availability.

## Test and Build Signals

This file is covered by builds that enable `CONFIG_BNX2X_SRIOV`; syntax or missing-type regressions should surface during bnx2x driver compilation. Useful build signals include successful compilation of the bnx2x PF/VF SR-IOV objects and absence of structure-size or array-bound warnings in code that populates TLVs.

Runtime validation requires SR-IOV-capable bnx2x hardware or equivalent test coverage exercising VF acquire, initialization, queue setup, filter programming, RSS/TPA updates, queue lifecycle, close/release, and PF bulletin updates. Negative-path signals should include `PFVF_STATUS_NO_RESOURCE`, `PFVF_STATUS_NOT_SUPPORTED`, CRC failures up to `BULLETIN_ATTEMPTS`, and behavior when `CHANNEL_DOWN` is set.
