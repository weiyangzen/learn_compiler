# Research: sources/linux/drivers/net/ethernet/qlogic/qed/qed_mcp.h

## Purpose

`qed_mcp.h` is the driver-facing MCP interface for the QED Ethernet driver. It declares the state structures, parameter blocks, feature helpers, mailbox command wrappers, load/unload APIs, link APIs, NVM APIs, resource-lock APIs, and management update APIs implemented primarily in `qed_mcp.c`. It also bridges generic QED driver code to the MFW HSI constants supplied by `qed_mfw_hsi.h`.

The header intentionally exposes both high-level operations, such as setting link state or reading NVM, and lower-level details such as `struct qed_mcp_info` because multiple QED modules need direct access to MCP-derived state during initialization, link handling, and shared-memory inspection.

## Important APIs and Data Structures

- Link input/state/capability structures:
  - `struct qed_mcp_link_speed_params` stores autonegotiation, advertised speed masks, and forced speed values. It has legacy speed fields plus extended speed masks for 1G through 100G variants.
  - `struct qed_mcp_link_pause_params` stores pause autonegotiation and forced RX/TX pause settings.
  - `struct qed_mcp_link_params` combines speed, pause, loopback, EEE, FEC, extended speed, and extended FEC mode inputs.
  - `struct qed_mcp_link_capabilities` stores default link, EEE, FEC, and extended speed/FEC capabilities learned from firmware or NVM.
  - `struct qed_mcp_link_state` stores current link-up state, line speed, PF-shaped speed, duplex, autonegotiation state, PFC, partner-advertised speeds/pause, SFP fault, EEE status, and active FEC mode.
- Function and protocol structures:
  - `struct qed_mcp_function_info` stores pause-on-host, PCI personality, bandwidth min/max, MAC, FCoE WWNs, outer VLAN/S-tag, and MTU.
  - Per-protocol stats structures and `union qed_mcp_protocol_stats` carry LAN, FCoE, iSCSI, and RDMA counters for MFW stats requests.
- Management update enums:
  - `enum qed_ov_eswitch`, `enum qed_ov_client`, `enum qed_ov_driver_state`, and `enum qed_ov_wol` define driver-visible values translated to `DRV_MSG_CODE_OV_*` mailbox parameters.
  - `enum qed_mfw_tlv_type`, `struct qed_mfw_tlv_generic`, and `union qed_mfw_tlv_data` describe TLV payload classes used for MFW TLV processing.
- NVM support:
  - `struct qed_mcp_nvm_common` and `struct qed_nvm_image_att` represent NVM command metadata and image attributes.
  - `QED_NVM_CFG_OPTION_*` flags drive `qed_mcp_nvm_get_cfg()` and `qed_mcp_nvm_set_cfg()`.
- Core MCP state:
  - `MCP_PF_ID_BY_REL()` and `MCP_PF_ID()` map relative PF IDs to MFW PF IDs, with special handling for BB/CMT style layouts.
  - `struct qed_mcp_info` stores mailbox command list/locks, command-block state, public SHMEM base, driver/MFW mailbox addresses, port address, mailbox sequence numbers, link input/output/capability state, function info, MFW mailbox current/shadow buffers, supported message length, MCP reset history, negotiated capabilities, debug-data sequence, and unload/event coordination status bits.
  - `struct qed_mcp_mb_params` is the generic mailbox transaction descriptor with command, parameter, optional source/destination union payloads, response fields, and flags.
- Resource locking:
  - `enum qed_resc_lock`, `struct qed_resc_lock_params`, and `struct qed_resc_unlock_params` describe generic MFW resource locks, retry/aging policy, owner reporting, and force-release behavior.

## Control Flow

The header defines the intended lifecycle. A PF initializes MCP access with `qed_mcp_cmd_init()`, initializes port address data with `qed_mcp_cmd_port_init()`, negotiates/reads capabilities, reads function configuration, sends `qed_mcp_load_req()`, completes load with `qed_mcp_load_done()`, handles mailbox events through `qed_mcp_handle_events()`, and eventually unloads with `qed_mcp_unload_req()` and `qed_mcp_unload_done()`.

Command submission is abstracted by `qed_mcp_cmd()` for sleepable contexts and `qed_mcp_cmd_nosleep()` for atomic/non-sleeping contexts. Richer command payloads use `struct qed_mcp_mb_params` internally in the implementation, but many callers only need command/parameter/response values. `QED_MB_FLAG_CAN_SLEEP` and `QED_MB_FLAG_AVOID_BLOCK` guide polling and timeout behavior.

Link flow is stateful. Callers obtain mutable input via `qed_mcp_get_link_params()`, update speed/pause/EEE/FEC fields, and call `qed_mcp_set_link()` to ask MFW to initialize or reset PHY/link. Current state and capabilities are retrieved via `qed_mcp_get_link_state()` and `qed_mcp_get_link_capabilities()`. `qed_mcp_is_ext_speed_supported()` is the inline capability check for extended speed/FEC handling.

NVM flow exposes both raw command helpers and higher-level APIs. `qed_mcp_nvm_rd_cmd()` sends an MFW NVM read command and returns the union-buffer result; `qed_mcp_nvm_read()`/`qed_mcp_nvm_write()` provide chunked device-level access; image enumeration and lookup use `qed_mcp_nvm_info_populate()`, `qed_mcp_get_nvm_image_att()`, and `qed_mcp_get_nvm_image()`.

Resource flow uses `qed_mcp_resc_lock_default_init()` to seed lock/unlock structs, `qed_mcp_resc_lock()` to request ownership with optional retries and aging, and `qed_mcp_resc_unlock()` to release or force-release ownership. Separate resource allocation APIs query or set MFW resource maxima for QED hardware resource types.

## Dependencies

The header includes Linux type, delay, allocation, and spinlock headers, plus FCoE interface definitions. It depends on `qed_hsi.h` for driver hardware/firmware data types and field helpers, and `qed_dev_api.h` for public QED enums and API types such as personalities, LEDs, resources, NVM images, and force-load policy.

Many declarations reference firmware HSI types that are defined outside this header, especially in `qed_mfw_hsi.h`: `union drv_union_data`, `struct bist_nvm_image_att`, `struct mdump_retain_data_stc`, `FW_MB_PARAM_FEATURE_SUPPORT_*`, and mailbox command/response definitions. The implementation in `qed_mcp.c` includes both headers to satisfy those contracts.

## Integration Points

- Core device initialization uses `struct qed_mcp_info` as `p_hwfn->mcp_info`, so this header is integrated with `struct qed_hwfn` ownership and PTT-based register access.
- Link modules and upper network code rely on `struct qed_mcp_link_params`, `struct qed_mcp_link_state`, and `qed_mcp_set_link()` to coordinate requested link configuration with MFW-reported link state.
- Configuration and management paths use `qed_mcp_ov_update_*()` for current config, driver state, MTU, MAC, WoL, and eswitch mode.
- Storage/RDMA/FCoE/iSCSI paths rely on `struct qed_mcp_function_info`, protocol personality values, WWNs, and protocol stats definitions.
- SR-IOV code uses `qed_mcp_ack_vf_flr()` and `qed_mcp_config_vf_msix()` to coordinate VF reset and interrupt resources with MFW.
- Diagnostic and recovery paths use MCP reset/halt/resume, parity mask, mdump retain, debug-data upload, process-kill counter, recovery prolog, and enhanced system lockdown status APIs.

## Risks

- `struct qed_mcp_info` is shared state protected by multiple locks. Callers that access fields directly must respect lock intent: `cmd_lock` for mailbox commands, `link_lock` for link state updates, and `unload_lock` for unload/event coordination.
- The PF ID macros encode hardware-generation-specific mapping. Incorrect use of relative PF IDs versus MCP PF IDs can target the wrong SHMEM function slot.
- Many enums are driver-facing translations of firmware constants rather than firmware values themselves. Implementation code must keep switch mappings in sync with `qed_mfw_hsi.h`.
- Link speed masks have legacy and extended forms with similar names but different bit assignments. Mixing `QED_EXT_SPEED_*`, `QED_EXT_SPEED_MASK_*`, and firmware `ETH_EXT_*` fields can produce invalid PHY requests.
- The mailbox union payload sizes are stored as `u8`; callers must not exceed `sizeof(union drv_union_data)` or the implementation will reject the transaction.
- Several APIs are PF-only or require initialized MCP state. Callers need to check `qed_mcp_is_init()` or handle `-EBUSY`/`-EINVAL` results in VF and early-probe paths.

## Test and Build Signals

- Header compatibility is primarily validated by building the QED driver and all enabled protocol clients (`CONFIG_QEDE`, `CONFIG_QED_SRIOV`, `CONFIG_QED_RDMA`, `CONFIG_QED_FCOE`, `CONFIG_QED_ISCSI`, `CONFIG_QED_LL2`).
- Warnings about incomplete types or conflicting prototypes would indicate drift between this header, `qed_mcp.c`, `qed_mfw_hsi.h`, and QED public API headers.
- Runtime signals include successful MCP initialization, successful load/unload handshakes, correct function info population, and valid link state retrieval through the getter APIs.
- Feature-gated code should be tested with firmware that both supports and lacks EEE, FEC control, extended speed/FEC control, virtual link, SmartLINQ, enhanced system lockdown, and resource commands.
- Resource lock tests should verify granted, busy, wrong-owner, already-released, force-release, permanent, and retrying lock behavior.
