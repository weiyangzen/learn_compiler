# Research: sources/linux/drivers/net/ethernet/broadcom/bnx2x/bnx2x_hsi.h

## Purpose

`bnx2x_hsi.h` is the host-side interface contract for the bnx2x firmware, management firmware, and hardware rings. It defines shared-memory layouts, NVRAM-derived configuration structures, mailbox words, DCBX/LLDP data, statistics blocks, DMAE and doorbell formats, status blocks, parser flags, Ethernet ramrod payloads, connection contexts, and Rx/Tx descriptor-visible structures.

The file is schema-heavy and intentionally close to hardware/firmware layout. Many structures contain endian-conditional field ordering and bit masks, so the header is part of the ABI between host driver, firmware image, MCP/MFW, and on-chip Storm processors.

## Important APIs/Data Structures

- Top-level dependencies: the header includes `bnx2x_fw_defs.h` for firmware sizing constants and `bnx2x_mfw_req.h` for management-firmware request definitions.
- Licensing and device configuration:
  - `struct license_key` stores iSCSI/FCoE target and initiator connection limits.
  - `struct mac_addr`, `struct shared_hw_cfg`, `struct port_hw_cfg`, `struct shared_feat_cfg`, and `struct port_feat_cfg` describe NVRAM/device configuration, pin mappings, PCIe behavior, SR-IOV, link/PHY settings, WoL, and feature defaults.
  - `struct shm_dev_info` groups bootcode revision, shared/port hardware config, and shared/port feature config.
- Function and shared memory:
  - Function constants define PF/VN/VF limits such as `E1_FUNC_MAX`, `E1H_FUNC_MAX`, `E2_FUNC_MAX`, and `E2_VF_MAX`.
  - `struct drv_port_mb` and `struct drv_func_mb` define driver-to-firmware and firmware-to-driver mailbox words, link status bits, load/unload messages, DCBX, AFEX, EEE, FLR, license, and pulse/status fields.
  - `struct shmem_region` is the primary shared-memory layout, including validity bits, device info, license keys, management firmware state, per-port mailboxes, and variable-length function mailboxes.
  - `struct shmem2_region` extends shared memory with DCC, FLR acknowledgements, DCBX offsets, VF-disable acknowledgement arrays, AFEX scratchpad parameters, driver flags, temperature, capability flags, and dump/diagnostic pointers.
- Multi-function and management:
  - `struct shared_mf_cfg`, `struct port_mf_cfg`, `struct func_mf_cfg`, `struct func_ext_cfg`, and `struct mf_cfg` describe multi-function protocol, bandwidth, MAC, AFEX VLAN, iSCSI/FCoE, and preservation settings.
  - `struct fw_flr_ack`, `struct fw_flr_mb`, `struct eee_remote_vals`, `struct os_drv_ver`, `struct ncsi_oem_fcoe_features`, `struct bdn_fc_npiv_tbl`, `struct mdump_driver_info`, and `struct ncsi_oem_data` cover FLR, EEE, NCSI/OEM, NPIV, and mini-dump handoff data.
- DCBX/LLDP:
  - `SHMEM_ARRAY_*` macros pack sub-dword shared-memory arrays.
  - `struct dcbx_ets_feature`, `struct dcbx_pfc_feature`, `struct dcbx_app_priority_entry`, `struct dcbx_app_priority_feature`, `struct dcbx_features`, `struct lldp_params`, `struct lldp_dcbx_stat`, `struct lldp_admin_mib`, `struct lldp_remote_mib`, and `struct lldp_local_mib` define DCBX administration, remote/local MIBs, PFC, ETS, and application-priority negotiation.
- Runtime hardware/firmware interface:
  - `struct atten_sp_status_block`, `struct hc_status_block_e1x`, `struct hc_status_block_e2`, `struct hc_sp_status_block`, and host wrapper structures define attention, fast-path, and slow-path status blocks.
  - `struct dmae_command` defines DMA engine commands, including source/destination, endianity, completion, CRC, VF/PF, and length fields.
  - `struct doorbell_hdr`, `struct eth_tx_doorbell`, `struct doorbell`, and `struct doorbell_set_prod` define host doorbell messages.
  - `struct igu_ack_register`, `struct igu_backward_compatible`, `struct igu_regular`, `union igu_consprod_reg`, `struct igu_ctrl_reg`, and IGU enums define interrupt/status-block acknowledgement formats.
  - `struct parsing_flags` and parser enums encode packet parser observations used by Rx CQEs and Tx parsing decisions.
- Ethernet ramrods and rings:
  - `struct client_init_ramrod_data`, `struct client_update_ramrod_data`, `struct eth_classify_rules_ramrod_data`, `struct eth_filter_rules_ramrod_data`, `struct eth_general_rules_ramrod_data`, `struct eth_multicast_rules_ramrod_data`, `struct eth_rss_update_ramrod_data`, and `struct eth_halt_ramrod_data` are slow-path command payloads.
  - `struct eth_context` groups Storm context fragments for a connection.
  - `struct eth_fast_path_rx_cqe`, `struct common_ramrod_eth_rx_cqe`, `struct eth_rx_cqe_next_page`, `struct eth_end_agg_rx_cqe`, and `union eth_rx_cqe` describe completion queue entries.
  - `struct eth_rx_bd`, `struct eth_rx_sge`, `struct spe_hdr`, and `union eth_specific_data` define Rx descriptors, SGE descriptors, and slow-path elements.

## Control Flow

The header itself has no functions, but it defines the data exchanged by several driver flows:

1. Firmware/shared-memory discovery: the driver reads `shmem_region` and `shmem2_region`, checks validity and size/offset fields, then interprets nested device configuration, DCBX, multi-function, and mailbox data.
2. Driver-to-MFW mailbox flow: the driver writes `drv_func_mb.drv_mb_header`/`drv_mb_param`, polls or waits for matching `fw_mb_header` acknowledgements, and maintains periodic `drv_pulse_mb` updates.
3. Link and management events: MFW updates mailbox/status fields, DCBX offsets, VF-disable bitmaps, AFEX requests, EEE results, and link status; the driver decodes the bit masks in these structures.
4. Slow-path Ethernet flow: the driver fills ramrod payload structures, references them from slow-path elements, rings doorbells, and consumes ramrod CQEs.
5. Fast-path Rx/interrupt flow: firmware writes CQEs and status-block indices in the formats defined here; the driver reads type/status flags, parser flags, RSS hash state, VLAN/payload lengths, and next-page entries.

## Dependencies

- Requires either `__LITTLE_ENDIAN` or `__BIG_ENDIAN`; the header explicitly errors if neither is defined.
- Uses kernel integer and endian types such as `u8`, `u16`, `u32`, `u64`, `__le16`, `__le32`, and `__be32`.
- Depends on constants from `bnx2x_fw_defs.h`, including status-block sizes, rule counts, RSS table/key sizes, and traffic/classification limits.
- Depends on `bnx2x_mfw_req.h` for management-firmware request structures and constants referenced by shared-memory flows.
- Many bit definitions are firmware ABI values, not local policy choices. They must match the loaded firmware and MCP/bootcode expectations.

## Integration Points

- Init code and firmware-file parsing rely on these structure sizes through `STRUCT_SIZE(...)` and generated firmware definitions.
- Main driver, link, DCB, statistics, SR-IOV, CNIC/iSCSI/FCoE, ethtool, and slow-path modules use these structures to communicate with firmware and hardware.
- `bnx2x_fw_defs.h` consumes HSI type names indirectly when deriving page capacities for Rx/Tx rings and event rings.
- `bnx2x_init_ops.h` and lower-level DMAE/register helpers use `struct dmae_command`, status-block, and Storm memory layout contracts defined here.

## Risks

- Layout drift is the largest risk. Even small changes to field order, packing, endian conditionals, or bit positions can break firmware ABI compatibility.
- The flexible `func_mb[]` in `struct shmem_region` depends on chip generation/function count; callers must not assume a fixed array length.
- Shared-memory offsets in `shmem2_region` can be absent or version-dependent. Callers must check size and `*_NONE` sentinel values before dereferencing.
- The `SHMEM_ARRAY_*` macros operate with bit arithmetic and evaluate their arguments inside shifts and array indexing; invalid widths or indices can corrupt neighboring fields.
- Duplicate-looking endian-specific mask definitions occur inside conditional structure declarations. Consumers must use masks with the correct field type and not assume native byte order for firmware-owned memory.
- Several fields carry firmware or bootcode version requirements in comments/macros. Using a command without checking required bootcode support can lead to ignored requests or timeouts.

## Test/Build Signals

- Compile coverage on both little-endian and big-endian configurations is important because many structures reorder fields conditionally.
- ABI-sensitive tests should verify `sizeof` and key offsets for shared-memory, mailbox, status-block, DMAE, CQE, and ramrod structures against firmware expectations.
- Runtime signals include successful driver load/unload mailbox handshakes, regular driver/MCP pulse exchange, valid link-status decoding, DCBX negotiation reads, and clean slow-path ramrod completions.
- Fast-path validation should cover Rx CQE type decoding, next-page handling, RSS hash capability bits, parser flags, VLAN fields, and TPA/end-aggregation CQEs.
