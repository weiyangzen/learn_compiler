# Research: sources/linux/drivers/net/ethernet/qlogic/qed/qed_mcp.c

## Purpose

`qed_mcp.c` implements the QED driver's runtime interface to the management firmware/MCP. It discovers MCP shared-memory offsets, sends driver mailbox commands, consumes MFW event notifications, translates firmware shared-memory fields into driver link/function state, and exposes operations for load/unload, link setup, NVM access, resource allocation, recovery, VF MSI-X setup, mdump/error handling, and management feature negotiation.

The file is the behavioral counterpart to `qed_mcp.h` and the firmware HSI definitions in `qed_mfw_hsi.h`: it turns constants such as `DRV_MSG_CODE_*`, `FW_MSG_CODE_*`, `public_*` layouts, and bitfield masks into concrete register/shared-memory transactions.

## Important APIs and Data Structures

- `qed_mcp_cmd_init()` allocates `struct qed_mcp_info`, initializes command/link/unload locks, loads public shared-memory offsets, and allocates current/shadow MFW mailbox buffers.
- `qed_mcp_free()` releases mailbox buffers and any queued `struct qed_mcp_cmd_elem` entries.
- `qed_mcp_cmd()` and `qed_mcp_cmd_nosleep()` are the main command wrappers. Both funnel through `qed_mcp_cmd_and_union()` and `_qed_mcp_cmd_and_union()`, which serialize mailbox access, assign sequence numbers, copy optional union payloads, wait for the matching firmware response, and block future commands on repeated MFW timeout unless `QED_MB_FLAG_AVOID_BLOCK` is set.
- `struct qed_mcp_cmd_elem` tracks one in-flight command with the caller's `struct qed_mcp_mb_params`, the expected mailbox sequence number, and completion state.
- `qed_mcp_read_mb()` snapshots the MFW-to-driver event mailbox into `mfw_mb_cur`; `qed_mcp_handle_events()` compares it with `mfw_mb_shadow`, dispatches changed message slots, acknowledges all messages back to shared memory in big-endian format, and updates the shadow copy.
- Link APIs include `qed_mcp_set_link()`, `qed_mcp_get_link_params()`, `qed_mcp_get_link_state()`, and `qed_mcp_get_link_capabilities()`. The implementation builds `struct eth_phy_cfg` payloads and parses `struct public_port` link status into `struct qed_mcp_link_state`.
- Function/config APIs include `qed_mcp_fill_shmem_func_info()`, `qed_mcp_get_mfw_ver()`, `qed_mcp_get_mbi_ver()`, `qed_mcp_get_media_type()`, `qed_mcp_get_transceiver_data()`, `qed_mcp_trans_speed_mask()`, and `qed_mcp_get_board_config()`.
- Load/unload APIs include `qed_mcp_load_req()`, `qed_mcp_load_done()`, `qed_mcp_unload_req()`, and `qed_mcp_unload_done()`. They exchange `load_req_stc`, `load_rsp_stc`, WoL parameters, driver roles, HSI versions, and force-load decisions with MFW.
- NVM and transceiver APIs include `qed_mcp_nvm_rd_cmd()`, `qed_mcp_nvm_read()`, `qed_mcp_nvm_write()`, `qed_mcp_nvm_resp()`, `qed_mcp_phy_sfp_read()`, `qed_mcp_nvm_info_populate()`, `qed_mcp_get_nvm_image_att()`, and `qed_mcp_get_nvm_image()`.
- Resource APIs include `qed_mcp_set_resc_max_val()`, `qed_mcp_get_resc_info()`, `qed_mcp_resc_lock()`, `qed_mcp_resc_unlock()`, and `qed_mcp_resc_lock_default_init()`. These translate driver `enum qed_resources` and lock IDs to MFW resource protocol fields.
- Feature/status APIs include `qed_mcp_get_capabilities()`, `qed_mcp_set_capabilities()`, `qed_mcp_is_smart_an_supported()`, `qed_mcp_is_esl_supported()`, `qed_mcp_get_esl_status()`, `qed_mcp_get_engine_config()`, and `qed_mcp_get_ppfid_bitmap()`.

## Control Flow

Initialization starts with `qed_mcp_cmd_init()`, which calls `qed_load_mcp_offsets()`. That routine reads `MISC_REG_SHARED_MEM_ADDR`, adds the MCP GRC base, reads section offsize entries from `struct mcp_public_data`, derives per-PF MFW and driver mailbox addresses, waits for `public_mfw_mb.sup_msgs` as a SHMEM-ready signal, records the current driver mailbox and pulse sequences, and snapshots the MCP reset history register. `qed_mcp_cmd_port_init()` later derives the per-port `public_port` address once port topology is known.

Mailbox command flow is strictly sequence-based. `_qed_mcp_cmd_and_union()` waits until no earlier command is pending, re-reads MCP offsets if the MCP reset history changed, increments `drv_mb_seq`, allocates a `qed_mcp_cmd_elem`, writes optional union data plus `drv_mb_param`, and finally writes `drv_mb_header` as the command ORed with the sequence. It then polls `fw_mb_header`; when the returned sequence equals the expected sequence, `qed_mcp_update_pending_cmd()` copies response code, response parameter, and optional union data into the caller's params. Timeouts log MCP CPU mode/state/program counters, may set `b_block_cmd`, and notify the hardware error path.

Load flow sends `DRV_MSG_CODE_LOAD_REQ` with role, timeout, force, HSI, driver type, firmware version, and config bitmap data. If MFW refuses because it expects old HSI version 1, the code retries with HSI 1. If MFW requires force load, the driver only retries when `qed_mcp_can_force_load()` permits it based on override policy and existing/loading driver roles; otherwise it cancels the load request to avoid disrupting active PFs. Successful responses distinguish engine, port, and function load ownership.

Event flow reads the MFW mailbox bytes, scans each supported message index, skips unchanged slots, sets `QED_MCP_IN_PROCESSING_BIT` unless unload bypass is active, and dispatches handlers for link changes, VF FLR notifications, DCBX/LLDP updates, UFP/OEM config, transceiver changes, error recovery, protocol stat requests, bandwidth and S-tag updates, fan failure, critical error, and TLV requests. After dispatch it clears the processing bit and writes the current message bitmap into the ack area.

Link setup uses `qed_mcp_set_link()` to convert driver link parameters into `eth_phy_cfg`, including pause, advertised speed, loopback, EEE, FEC, and extended speed/FEC fields when the negotiated capability bits allow them. After sending `INIT_PHY` or `LINK_RESET`, it calls `qed_mcp_handle_link_change()` directly to refresh driver state even when MFW does not raise an attention. Link parsing reads `public_port.link_status`, optionally reads per-PF virtual link status from `public_func`, updates bandwidth shaping, partner capabilities, pause, EEE, and FEC state, then calls `qed_link_update()`.

NVM flow chunks reads and writes through the limited `MCP_DRV_NVM_BUF_LEN` union payload. Reads use `DRV_MSG_CODE_NVM_READ_NVRAM` and copy the MFW-returned transaction size. Writes support PUT_FILE begin/data and direct NVRAM writes, handle MFW-requested next offsets for MBI upgrade, periodically sleep to avoid CPU hogging, and invalidate cached NVM image info after successful write commands.

## Dependencies

This file depends on Linux kernel primitives for allocation, byte order, delays, errors, locks, lists, and Ethernet helpers. It uses QED-internal register access and device APIs from `qed.h`, `qed_hw.h`, `qed_reg_addr.h`, `qed_dev_api.h`, `qed_hsi.h`, and `qed_cxt.h`. It invokes DCBX handling from `qed_dcbx.h`, SR-IOV/VF handling from `qed_sriov.h`, recovery and error notification helpers, bandwidth/QM configuration helpers, PTT acquisition/release, and slowpath update functions.

Firmware contract dependencies are concentrated in `qed_mfw_hsi.h`: mailbox layouts (`public_drv_mb`, `public_mfw_mb`), public sections, `public_port`, `public_func`, `public_path`, NVM config structures, command/response codes, feature bits, link-status masks, transceiver constants, resource opcodes, and union payload structures. Driver-facing state and prototypes come from `qed_mcp.h`.

## Integration Points

- Hardware initialization calls `qed_mcp_cmd_init()`, `qed_mcp_cmd_port_init()`, `qed_mcp_get_capabilities()`, `qed_mcp_set_capabilities()`, `qed_mcp_fill_shmem_func_info()`, load request/done, and later unload request/done.
- Link management uses the `qed_mcp_link_*` state stored in `p_hwfn->mcp_info`, with updates pushed to upper layers through `qed_link_update()` and bandwidth helpers.
- Interrupt/DPC handling invokes `qed_mcp_handle_events()` when MFW mailbox attention arrives.
- SR-IOV integration handles MFW VF-disabled notifications through `qed_iov_mark_vf_flr()`, `qed_schedule_iov()`, and `qed_mcp_ack_vf_flr()`, and configures VF MSI-X counts through BB/AH-specific mailbox commands.
- Storage/offload integration appears through protocol personality resolution, protocol stats requests, iSCSI/FCoE/RDMA stats payloads, DCBX events, UFP traffic class updates, and NVM image accessors.
- Recovery and diagnostics integrate with `qed_schedule_recovery_handler()`, `qed_hw_err_notify()`, mdump retain/ack commands, MCP halt/resume, parity masking, raw debug-data upload, and ESL management status.

## Risks

- Mailbox serialization relies on correct sequence-number matching and spinlock discipline. Any path that writes mailbox fields out of order or mishandles `cmd_lock` can corrupt the sole command channel shared with MFW.
- Timeout handling sets `b_block_cmd`, intentionally preventing later mailbox commands. This protects against a non-responsive MFW but can cascade into broad device-management failures if triggered spuriously.
- Shared-memory offset rereads depend on `MISCS_REG_GENERIC_POR_0`; stale offsets after an MCP reset would make later reads/writes target wrong SHMEM regions.
- Endianness is subtle. MFW mailbox event bytes are read as big-endian data and acked as big-endian, while some union payloads such as MAC addresses are arranged in native order because PCI swaps in 32-bit granularity.
- Capability-gated paths must remain aligned with firmware. Extended speed/FEC, EEE, virtual link, SmartLINQ, enhanced system lockdown, and resource commands all depend on MFW support bits or response codes.
- Chunked NVM writes are stateful and can be lengthy. Incorrect length/offset packing or ignoring MFW-requested next offsets could corrupt firmware images or configuration.
- Event handling can be bypassed during unload. The `QED_MCP_BYPASS_PROC_BIT`/`QED_MCP_IN_PROCESSING_BIT` protocol prevents races but missed or delayed events during unload are intentional and should not be mistaken for normal dispatch.
- Some operations are PF-only and reject VFs; callers must avoid exposing PF-only MCP/NVM/media operations through VF paths.

## Test and Build Signals

- A kernel build covering `drivers/net/ethernet/qlogic/qed/` should catch struct layout, enum, prototype, and missing-symbol drift against `qed_mcp.h` and `qed_mfw_hsi.h`.
- Useful runtime signals include successful MCP offset discovery, no `MFW is not initialized` notices, successful `LOAD_REQ`/`LOAD_DONE`, feature support logging, and stable link updates after `INIT_PHY`.
- Mailbox health can be inferred from absence of `The MFW failed to respond`, absence of `The MFW mailbox is occupied`, and no command blocking after normal operations.
- Link testing should cover physical and virtual-link modes, EEE and FEC capability combinations, extended speed programming, link reset, and bandwidth min/max updates.
- NVM testing should include small and multi-chunk reads, writes with PUT_FILE_DATA MFW offset feedback, BIST image enumeration, and cache invalidation through `nvm_info.valid`.
- Event testing should stimulate each supported MFW message slot where possible: link change, VF FLR, DCBX updates, transceiver changes, recovery, stats requests, bandwidth/S-tag changes, fan/critical error, and TLV request.
