# Research: sources/linux/include/linux/bnge/hsi.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_60f2e9b0f214_0001: lines 1-5194
- chunk_ec25eefbc04d_0002: lines 5195-12030
- chunk_c54f62a37a01_0003: lines 12031-12609

## Synthesized Findings

### chunk_60f2e9b0f214_0001 lines 1-5194

# Chunk Research: chunk_60f2e9b0f214_0001

Source path: `sources/linux/include/linux/bnge/hsi.h`
Line range: 1-5194

## Scope

This chunk is the opening 5,194 lines of Broadcom's generated BNGE HSI/HWRM interface header. It opens the `_BNGE_HSI_H_` include guard, declares common HWRM request/response headers, TLV envelope metadata, command numbers, return codes, completion formats, asynchronous event formats, and many request/response structs for function, resource, backing-store, PTP, doorbell pacing, and port PHY/MAC configuration.

The content is declaration-only. It defines C struct layouts and preprocessor constants that encode the firmware ABI between the BNGE driver and Broadcom device firmware. There are no functions, variables, or executable statements in this chunk.

## APIs and Constants

- Common transport API:
  - `struct hwrm_cmd_hdr`, `struct hwrm_resp_hdr`, `struct input`, and `struct output` define the canonical HWRM request and response prefixes: `req_type`, `cmpl_ring`, `seq_id`, `target_id`, `resp_addr`, `error_code`, and `resp_len`.
  - `struct hwrm_short_input` defines the short-command indirection format with `SHORT_REQ_SIGNATURE_SHORT_CMD`, target selectors, request size, and DMA request address.
  - `struct tlv` plus `CMD_DISCR_TLV_ENCAP` and `TLV_TYPE_*` constants define optional TLV encapsulation, including HWRM request/response, RoCE congestion-control TLVs, and Engine CKV cryptographic TLVs.

- Command and status namespace:
  - `struct cmd_nums` contains the `HWRM_*` request-number namespace, covering base version/query commands, function and VF lifecycle commands, port/queue/VNIC/ring/stat commands, CFA/TFC/TF flow commands, engine/crypto commands, manufacturing/debug commands, and NVM commands through `HWRM_LAST`.
  - `struct ret_codes` defines firmware return values from success through parameter/resource/security/TLV errors, busy/locked states, `HWRM_ERR_CODE_TLV_ENCAPSULATED_RESPONSE`, unknown error, and unsupported command.
  - `struct hwrm_err_output` carries generic error response metadata plus `cmd_err` and `valid`.
  - Global constants define maximum request/response lengths, hash sizes, response valid key, special target IDs, and the HWRM interface version `1.15.1.1`.

- Version and completion records:
  - `hwrm_ver_get_input/output` query HWRM, management, net control, and RoCE firmware versions; device capability flags; chip identity; request/response sizing; timeout limits; and PSP/RoCE capacity values.
  - `eject_cmpl`, `hwrm_cmpl`, `hwrm_fwd_req_cmpl`, and `hwrm_fwd_resp_cmpl` define completion queue records for stat ejection, normal HWRM completion, forwarded requests, and forwarded responses.

- Asynchronous event records:
  - `hwrm_async_event_cmpl` defines the generic async event layout and the event-id namespace for link, reset, error recovery, VF/PF, flow aging, EEM, deferred response, PTP/PHC/PPS, debug-buffer, doorbell, context, UDCC, host coredump, and HWRM error events.
  - Specialized 16-byte event structs decode selected `event_data1`/`event_data2` fields, including link status, port connection policy, link-speed config changes, reset notifications, error recovery, ring monitor, VF config change, default VNIC allocation/free, hardware flow aging, EEM cache flush, deferred responses, echo requests, PHC/PPS timestamping, debug-buffer production, generic HWRM errors, and error-report subtypes such as pause storm, invalid signal, NVM, doorbell drop threshold, thermal, and dual-data-rate unsupported.

- Function and VF management:
  - `hwrm_func_reset`, `hwrm_func_getfid`, `hwrm_func_vf_alloc/free/cfg`, `hwrm_func_qcaps/qcfg/cfg`, `hwrm_func_qstats/qstats_ext/clr_stats`, `hwrm_func_vf_resc_free`, `hwrm_func_drv_rgtr/unrgtr/qver`, and `hwrm_func_drv_if_change` structs define request/response ABIs for function identity, reset scope, SR-IOV VF allocation, VF and PF resource sizing, driver registration/version negotiation, statistics, and interface up/down notification.
  - Capability/configuration structs expose many device feature flags: DCBX/LLDP agents, short commands, flow handles, CFA/EEM/TruFlow, secure boot/SOC, RoCE counters, hot/fast reset, PTP/PPS/PTM, KTLS/QUIC, doorbell pacing/recovery, generic stats, SynCE, hardware LAG, on-chip context, enhanced VF scale, TFC NIC flows, peer mmap, timed transmit, host coredump, and RoCE VF resource management.
  - `hwrm_func_cfg_cmd_err` enumerates command-specific failure reasons for resource updates, bandwidth application, EVB, asset tests, RDMA SR-IOV, KTLS/QUIC contexts, KDNET mode, and scheduler queue configuration.

- Resource and backing-store configuration:
  - `hwrm_func_resource_qcaps` and `hwrm_func_vf_resource_cfg` describe min/max resource reservations for VFs, MSI-X, RSS/COS, completion/TX/RX rings, L2 contexts, VNICs, stat contexts, hardware ring groups, scheduler inputs, KTLS contexts, and QUIC contexts.
  - `hwrm_func_backing_store_qcaps` and `hwrm_func_backing_store_cfg` define the original backing-store ABI for QP, SRQ, CQ, VNIC, stats, TQM SP/FP rings, MRAV, TIM, TKC/RKC, and fast QPMD contexts. The large v1 config request carries page-table level/page-size selectors, page-directory DMA addresses, entry counts, and entry sizes for each context class.
  - `struct tqm_fp_ring_cfg` models one TQM fast-path ring backing-store descriptor.
  - The v2 backing-store API (`hwrm_func_backing_store_cfg_v2`, `qcfg_v2`, and `qcaps_v2`) generalizes backing-store setup by type/instance with page directory, entry count, entry size, page size/PBL level, split-entry descriptors, and optional next backing-store offset. It covers context types, shadow doorbells, table scopes, XID partitions, trace buffers, TTX pacing rings, MR/AV/SQ/IQM, and MPC traces.
  - Split-entry helper structs (`qpc_split_entries`, `srq_split_entries`, `cq_split_entries`, `vnic_split_entries`, `mrav_split_entries`, `ts_split_entries`, `ck_split_entries`, `mr_split_entries`, `av_split_entries`, and `sq_split_entries`) define typed interpretations for the v2 `split_entry_*` fields.

- Error recovery, time sync, key contexts, and pacing:
  - `hwrm_error_recovery_qcfg` returns firmware health, heartbeat, reset, bailout, and recovery register locations, masks, delays, and polling periods.
  - `hwrm_func_echo_response` provides the response to firmware echo async events.
  - `hwrm_func_ptp_pin_qcfg/cfg`, `hwrm_func_ptp_cfg`, `hwrm_func_ptp_ts_query`, and `hwrm_func_ptp_ext_cfg/qcfg` cover PTP pin capability/configuration, frequency/phase/time adjustment, PPS/PTM timestamp query, and PHC master/secondary failover.
  - `hwrm_func_ttx_pacing_rate_prof_query` and `hwrm_func_ttx_pacing_rate_query` expose timed-transmit pacing profiles and profile rate tables.
  - `hwrm_func_key_ctx_alloc/free` allocate and free TX/RX KTLS and QUIC key-context partitions and optional host DMA buffers.
  - `hwrm_func_dbr_pacing_qcfg` returns doorbell pacing status, FIFO register locations, watermark/fifo-room masks, NQ event state, throttling arm register data, primary NQ, and pacing threshold.

- Port PHY and partial MAC configuration:
  - `hwrm_port_phy_cfg` configures PHY reset, force, autoneg restart, EEE, FEC variants, force-link-down, link training, precoding, auto/forced speeds including PAM4 and speed2 encodings, pause, loopback, wirespeed, preemphasis, and LPI timer.
  - `hwrm_port_phy_qcfg` reports link state, autoneg state, speed/duplex/pause, module status, PHY type, media/transceiver package, EEE, partner advertisements, FEC support/enabled state, vendor strings, PAM4 support, link-down reasons, speed2 masks, active lanes, and validity.
  - The chunk begins `hwrm_port_mac_cfg_input` and includes flags/enables for link-matched MAC settings, VLAN/tunnel/DSCP priority-to-COS mapping, PTP RX/TX timestamp capture, OOB WOL, one-step TX timestamping, all-packet RX timestamping, IPG, MAC loopback, COS field selection, PTP frequency adjustment, and PTP load control. The struct continues beyond this chunk.

## Control Flow

There is no runtime control flow in this header. The only compile-time control flow visible here is the top-level `_BNGE_HSI_H_` include guard, which opens in this chunk and closes later in the file.

The protocol flow implied by the layouts is consistent across commands:

- A driver fills a command-specific `*_input` struct beginning with the common HWRM request prefix and sets `req_type` to one of the `HWRM_*` constants.
- Optional `flags` fields request boolean actions, while `enables` fields identify which optional input fields firmware should consume.
- Firmware writes a command-specific `*_output` struct beginning with the common response prefix, sets an `error_code`, response length, payload fields, and usually a final `valid` byte.
- Longer-running or unsolicited firmware events arrive through completion records, particularly `hwrm_async_event_cmpl` and its specialized layouts.
- Forwarded request/response completions use DMA buffer address fields and valid bits to route HWRM traffic between functions.

## State and Data Model

The state modeled here is firmware/device state, not locally owned software state. The structs are the ABI representation of:

- HWRM command identity, sequencing, target routing, response DMA addresses, and completion rings.
- Firmware and device capability state: version numbers, chip identity, feature flags, request/response size limits, timeout values, and maximum supported resource counts.
- Function/PF/VF configuration state: FIDs, PCI IDs, default MAC/VLAN/IP, MTU/MRU, VNIC IDs, ring and context counts, scheduler queues, bandwidth encodings, EVB mode, KDNET, LAG, RoCE per-VF caps, key-context partitions, and PCIe link/compliance data.
- Statistics and event state: packet/byte counters, TPA counters, async event IDs, timestamps, reset/error details, debug trace producer offsets, and doorbell pacing registers.
- DMA-backed context memory: page-directory addresses, page sizes, PBL levels, entry sizes, entry counts, split resource counts, and initialization offsets/values for backing-store types.
- Port/link state: PHY speed masks and forced speeds, autoneg/duplex/pause, EEE, FEC, loopback, module status, transceiver metadata, link-down reasons, PTP pin/time configuration, and partial MAC timestamp/COS/WOL settings.

Field types are Linux fixed-width/endian typedefs such as `__le16`, `__le32`, `__le64`, `__be16`, `__be32`, `__s32`, and `u8`. Numeric constants are hardware/firmware encodings and should be treated as ABI values.

## Dependencies

- The header depends on Linux integer and endian typedefs being available before or through its include context: `u8`, `__le16`, `__le32`, `__le64`, `__be16`, `__be32`, and `__s32`.
- It is generated from Broadcom HSI/HWRM firmware definitions. Consumers must match the firmware interface version and struct sizes expected by device firmware.
- Request and response structs depend on the command-number namespace in `struct cmd_nums` and the return-code namespace in `struct ret_codes`.
- Many structures depend semantically on DMA allocation and address handling outside this chunk: response buffers, short-command request buffers, forwarded request/response buffers, backing-store page directories, and key-context host DMA buffers.
- Port, PHY, PTP, doorbell, and error-recovery structs depend on driver code that knows how to interpret register address-space encodings, masks, shifts, and device-specific resource ownership.
- The chunk declares only ABI layouts; actual initialization, endian conversion, mailbox submission, completion polling, event dispatch, and error handling live in other BNGE driver source files.

## Risks

- This is an automatically generated ABI header. Manual edits to field order, field sizes, numeric constants, or reserved padding can break firmware communication even when C compilation still succeeds.
- Many macros are global and have broad names such as `HWRM_LAST`, `CMPL_V`, `TLV_FLAGS_MORE`, `FUNC_*`, and `PORT_*`; include ordering or macro reuse can cause namespace collisions.
- Struct layouts are layout-sensitive firmware contracts. Consumers must not assume host-endian values or native integer alignment semantics beyond the declared Linux endian types and generated sizes.
- The `valid` byte convention is critical for responses and completions; reading payload fields before firmware marks them valid can expose stale DMA data.
- `flags` and `enables` have different semantics. Setting a value field without its corresponding enable bit, or setting contradictory enable/disable flags, can produce firmware rejection or undefined device configuration.
- Many fields encode bit ranges with `*_MASK` and `*_SFT` constants. Incorrect masking/shifting can corrupt adjacent configuration bits, especially for packed bandwidth, register-address-space, page-size/PBL-level, COS-selection, and speed fields.
- DMA addresses in `resp_addr`, `req_addr`, forwarded buffers, backing-store page directories, and key-context buffers must be valid for the device and sized consistently with the advertised entry counts and page-table levels.
- Error-recovery and doorbell-pacing outputs expose register address-space encodings; using them with the wrong BAR/GRC/PCI config access path can poll or write the wrong device state.
- The chunk boundary splits `struct hwrm_port_mac_cfg_input`; this range alone is not a complete C translation unit fragment after line 5194.

## Unresolved Cross-Chunk References

- `_BNGE_HSI_H_` is opened in this chunk and closes later in `hsi.h`.
- `struct hwrm_port_mac_cfg_input` begins at line 5121 and is incomplete at line 5194. Its remaining PTP fields, closing brace, output struct, command errors, and subsequent port MAC query/configuration definitions are in the next chunk.
- Command numbers visible in `struct cmd_nums` reference many request/response structs that are not yet declared by line 5194, including later queue, VNIC, ring, CFA, TF/TFC, NVM, debug, management-filter, and other port commands.
- Async event IDs in `hwrm_async_event_cmpl` include event types whose specialized structs are not present in this chunk, such as doorbell pacing NQ updates, context errors, UDCC session changes, host coredump, PSP key rotation, and firmware trace message details.
- Backing-store v2 type lists include table-scope, shadow doorbell, XID partition, trace, MR/AV/SQ/IQM, and MPC resources whose full management commands appear outside this range.
- The actual BNGE mailbox submission path, completion parser, async event dispatcher, DMA allocation code, and HWRM endian conversion helpers are outside this header chunk and must be consulted to validate how these ABI structs are used.


### chunk_ec25eefbc04d_0002 lines 5195-12030

# Chunk Research: chunk_ec25eefbc04d_0002

Source path: `sources/linux/include/linux/bnge/hsi.h`
Line range: 5195-12030

## Scope

This chunk is a large middle slice of the Broadcom NetXtreme-E HWRM hardware/software interface header. It is almost entirely ABI data: packed-looking C structs, fixed-width fields, and associated `#define` constants for command flags, enables, enum values, bit masks, error codes, and response validity markers. There are no functions, inline helpers, executable statements, loops, or local storage objects in this range.

The slice starts inside the tail of `hwrm_port_mac_cfg_input` from the previous chunk, then defines `hwrm_port_mac_cfg_output`. It continues through port statistics, PHY access, LED control, FDR statistics, queue/DCB controls, VNIC/RSS/TPA setup, ring allocation, CFA filters, tunnel destination port management, statistics contexts, PCIe/generic/RoCE statistics, firmware reset/state/structured-data/IPC/livepatch/sync/security commands, forwarded-response commands, monitor/debug/coredump commands, WOL filters, and the beginning of the NVM management/update command family. The requested range ends inside `hwrm_nvm_install_update_output`; the rest of that response and its command-error struct are after this chunk.

## APIs And Data Defined

- HWRM command structs follow a repeated request/response ABI shape. Requests usually begin with `req_type`, `cmpl_ring`, `seq_id`, `target_id`, and `resp_addr`; responses usually begin with `error_code`, `req_type`, `seq_id`, `resp_len`, and end with `valid`.
- Port and MAC/PHY APIs cover `hwrm_port_mac_cfg_output`, `hwrm_port_mac_ptp_qcfg_*`, port TX/RX stats buffers, extended/PFC/loopback/ECN stats, stats clear commands, timestamp query, PHY capability query, PHY I2C/MDIO read/write commands, LED config/query/capability commands, FDR statistics, and MAC loopback capabilities.
- Queue/DCB APIs define port queue discovery and configuration, PFC enablement, priority-to-CoS mapping, CoS-to-bandwidth ETS/SP parameters, DSCP capabilities and DSCP-to-priority mapping, and PFC watchdog timeout configuration/query.
- VNIC APIs include allocation, update, free, config, capabilities, TPA/GRO/RSC config/query, RSS config/query and RSS CoS load-balance context allocation/free, plus placement-mode configuration.
- Ring APIs include ring allocation/free/reset, completion/NQ interrupt aggregation capability/query/config, and ring-group allocation/free.
- CFA/tunnel APIs include L2 filter allocation/free/config, RX mask configuration, tunnel filter allocation/free, ntuple filter output/config/free definitions, and tunnel destination port allocation/free. Flow-id special constants include `DEFAULT_FLOW_ID`, `ROCEV1_FLOW_ID`, `ROCEV2_FLOW_ID`, and `ROCEV2_CNP_FLOW_ID`.
- Statistics APIs define context hardware stats, extended context stats, engine stats, stat context allocation/free/query/clear commands, PCIe stats buffers including a v2 layout, generic stats, doorbell error stats, and RoCE base/extended stats buffers.
- Firmware APIs include reset/status, set/get time, structured data headers and payload formats for DCBX, LLDP, RSS v2, power information, peer mmap, MSI-X-per-VF, debug token claims, structured-data set/get commands, IPC message/mailbox commands, ECN config/query, health check, livepatch query/apply, sync, firmware state quiesce/unquiesce/backup/restore, and secure configuration.
- Forwarding APIs define `hwrm_exec_fwd_resp_*`, `hwrm_reject_fwd_resp_*`, `hwrm_fwd_resp_*`, and `hwrm_fwd_async_event_cmpl_*`, carrying encapsulated requests/responses/events between HWRM targets.
- Monitor/debug/WOL/NVM APIs include temperature, regulator power, core frequency, power/PAX histograms, WOL filter allocation/free/query/reason commands, debug capability/config/crashdump medium/coredump list/initiate/retrieve commands, and NVM raw read/write/dump, directory, write/modify/find/erase/dev-info/mod-dir-entry/verify/install-update commands.

Important structured data families:

- `tx_port_stats`, `rx_port_stats`, `tx_port_stats_ext`, `rx_port_stats_ext`, `port_lpbk_stats`, `port_stats_ecn`, and `port_stats_ext_pfc_adv` are DMA/stat buffer layouts rather than direct HWRM response payloads.
- `ctx_hw_stats`, `ctx_hw_stats_ext`, `ctx_eng_stats`, `pcie_ctx_hw_stats`, `pcie_ctx_hw_stats_v2`, `generic_sw_hw_stats`, `stat_query_roce_stats_data`, and `stat_query_roce_stats_ext_data` are larger statistics payloads returned directly or via host DMA buffers.
- `hwrm_struct_hdr` plus `hwrm_struct_data_*` records form a second-level structured-data ABI used by `hwrm_fw_set_structured_data_*` and `hwrm_fw_get_structured_data_*`.

## Control Flow

There is no runtime control flow in this chunk. The operational flow is encoded by request/response pairing and by resource lifecycle conventions:

1. Drivers allocate or query a resource with a request struct, passing a DMA response address or data-buffer address where required.
2. Firmware fills the matching output struct and sets `valid`; callers inspect `error_code`, `resp_len`, command-specific result fields, and optional command-error payloads.
3. Allocated resources such as VNICs, rings, ring groups, L2/tunnel/ntuple filters, RSS contexts, stat contexts, tunnel destination ports, WOL filters, and NVM directory items are later updated, queried, reset, cleared, or freed using their returned IDs.
4. For stats and large data commands, callers supply host DMA buffers and explicit size fields such as `tx_stat_size`, `rx_stat_size`, `pcie_stat_size`, `generic_stat_size`, `roce_stat_size`, `data_len`, or WOL pattern buffer sizes.
5. Firmware-management commands often use multi-step control flows outside this file: query capabilities/status, initiate reset/sync/livepatch/state backup, poll completion/status bits, and then continue or recover.

The chunk therefore contributes ABI contracts to many driver control paths but does not itself sequence them.

## State And Data Effects

- Port/MAC/PHY state affected by consumers includes MTU/MRU reporting, PTP timestamp register access details, loopback capability/state, PHY speed/EEE/PAM4 capability data, PHY EEPROM/register access through I2C/MDIO, LED modes, FDR collection windows, and hardware port counters.
- Queue/DCB state includes queue service profiles, default queue lengths, PFC and PFC watchdog enable bits, priority-to-CoS maps, CoS min/max bandwidth, ETS/SP TSA assignment, bandwidth weights, DSCP-to-priority maps, and watchdog timeouts.
- VNIC/ring state includes VNIC handles, default/target ring IDs, RSS tables and hash keys, TPA/GRO/RSC aggregation policy, placement thresholds, RSS load-balance contexts, hardware rings, completion coalescing, NQ behavior, ring groups, and statistics context binding.
- CFA/tunnel state includes packet filter tables, multicast/VLAN receive masks, L2/tunnel/ntuple filter IDs, flow IDs, tunnel destination port IDs, dynamic UPAR usage, mirror VNICs, destination FIDs/rings/VNICs, and optional meter IDs.
- Stats state includes counter snapshots, optional clear-on-read behavior through `COUNTER_MASK` flags, stat context allocation/free state, RoCE and PCIe DMA stats buffers, and doorbell error counters.
- Firmware and debug state includes firmware reset status, wall-clock time, structured DCBX/LLDP/RSS/power/peer-map data, IPC messages, firmware ECN, boot health bits, livepatch active/install versions, NVM/firmware sync status, quiesce/backup/restore status, secure access controls, forwarded HWRM traffic, temperature/power/frequency telemetry, histograms, crashdump/coredump configuration, and debug token claim data.
- NVM state includes raw flash access, directory entries, firmware package writes/modifications, item erase/modification, install/verify results, device/firmware version reporting, security SoC NVM selection, batching, defragmentation permission, and reset requirements.

All multi-byte fields use Linux endian typedefs (`__le16`, `__le32`, `__le64`, `__be16`) or signed fixed-width types. Correct endian conversion is part of the ABI contract for every consumer.

## Dependencies

- The file depends on Linux fixed-width and endian typedefs such as `u8`, `char`, `__s32`, `__s64`, `__le16`, `__le32`, `__le64`, and `__be16`.
- HWRM command dispatch code outside this chunk must know command IDs for each `req_type`, allocate coherent DMA buffers, populate `resp_addr`, poll or wait for completions, and validate the terminal `valid` byte.
- Resource IDs exchanged here depend on allocation commands from this and neighboring chunks: `port_id`, `vnic_id`, `ring_id`, `logical_ring_id`, `ring_group_id`, `stat_ctx_id`, `rss_ctx_idx`, `rss_cos_lb_ctx_id`, `l2_filter_id`, `tunnel_filter_id`, `ntuple_filter_id`, `tunnel_dst_port_id`, `wol_filter_id`, and NVM `dir_idx`.
- Stats query commands depend on host buffers whose layout is defined by separate structs in this same chunk; the caller must pair each size/address field with the right payload struct.
- Structured-data commands depend on `hwrm_struct_hdr` and the matching `STRUCT_HDR_STRUCT_ID_*` constants to parse or compose a buffer of one or more typed records.
- Firmware reset, sync, state backup/restore, livepatch, secure config, debug, coredump, and NVM commands depend on firmware privilege, current device state, resource locks, and command-specific error-code payloads.
- The header is an ABI mirror of firmware/hardware definitions; consumers elsewhere in the driver must remain synchronized with the exact layout, size comments, and command-specific bit definitions.

## Risks And Invariants

- Layout is the primary invariant. Field order, width, padding arrays, endian annotations, and the final `valid` byte must match firmware exactly; even a small edit can corrupt every subsequent field.
- Request/response size comments are not enforced locally. Any generator or manual change must keep comments, struct layout, DMA buffer sizes, and firmware expectations aligned.
- Many flags use masks and shifts in packed fields. Callers must preserve unrelated bits, apply shifts correctly, and distinguish enum values from already-shifted field encodings.
- Several APIs use repeated per-priority, per-CoS, per-queue, or per-LED fields instead of arrays. Copy/paste mistakes can silently configure the wrong priority, CoS queue, LED, or bandwidth entry.
- Large stats buffers are append-only ABI surfaces in practice. Reordering counters or using the wrong versioned struct, especially `pcie_ctx_hw_stats` versus `pcie_ctx_hw_stats_v2`, would mislabel telemetry.
- DMA-address fields such as stat buffers, RSS tables, NVM data buffers, WOL pattern buffers, structured-data buffers, backup/restore page directories, coredump buffers, and livepatch payloads require valid DMA mapping, size validation, and lifetime management outside this header.
- Resource lifecycle is distributed. Losing a returned ID, freeing with the wrong type, or configuring a stale ID can leak firmware resources or retarget traffic.
- Error code namespaces are command-specific and sometimes share numeric values with different names. Generic error handling must not assume one command's `*_CMD_ERR_CODE_*` meanings apply to another.
- Boundary risk at the start: line 5195 is inside `hwrm_port_mac_cfg_input`; this chunk only sees the tail fields for PTP frequency/phase adjustment and the following output struct.
- Boundary risk at the end: line 12030 is inside `hwrm_nvm_install_update_output`, before `problem_item`, `reset_required`, padding, `valid`, and `hwrm_nvm_install_update_cmd_err`.

## Unresolved Cross-Chunk References

- The beginning of `hwrm_port_mac_cfg_input` and its flags/enables before line 5195 are outside this chunk.
- The continuation of `hwrm_nvm_install_update_output` after line 12030 and the following `hwrm_nvm_install_update_cmd_err` are outside this chunk.
- Command opcode definitions for `req_type` are not in this range; the chunk only defines payload layouts and associated field constants.
- Consumer-side HWRM transport, locking, completion handling, DMA mapping, endian conversion, and timeout policy are outside this header slice.
- Other chunks define earlier and later HWRM command families, so resource IDs and shared constants may be produced or consumed by APIs not visible here.
- Firmware documentation or generator input is needed to validate whether every reserved field, duplicate numeric value, result code, and size annotation is intentional.


### chunk_c54f62a37a01_0003 lines 12031-12609

# Chunk Research: chunk_c54f62a37a01_0003

Source path: `sources/linux/include/linux/bnge/hsi.h`  
Line range: 12031-12609

## Scope and Role

This chunk is the tail of the generated BNGE HSI hardware/firmware interface header. It completes the `hwrm_nvm_install_update_output` result namespace started before the chunk, then declares firmware command request/response/error wire layouts for NVM flush, NVM variables, NVM defragmentation, VPD field access, NVM profile programming, firmware self-tests, doorbell records, and firmware health status discovery. The file ends at line 12609 with the `_BNGE_HSI_H_` include guard close, so this chunk also establishes that there are no later declarations in this header.

All declarations are ABI-facing C data contracts rather than executable logic. The header uses Linux fixed-width and endian-qualified types such as `u8`, `u32`, `u64`, `__le16`, `__le32`, and `__le64`; consumers must perform the usual CPU-to-little-endian conversions before sending HWRM commands.

## APIs and Data Contracts

The chunk exports these public structs and constants:

- `hwrm_nvm_install_update_output` tail fields and result constants: lines 12031-12049 finish result values including duplicate item, zero-length item, install checksum/data/authentication errors, item not found, item locked, `problem_item`, `reset_required`, and `valid`. The struct itself begins before this chunk, so merged research must stitch this section to the previous chunk.
- `struct hwrm_nvm_install_update_cmd_err`: lines 12052-12064 define an 8-byte command-error payload with `code` values for unknown, fragmentation error, no space, anti-rollback, no voltage regulator support, defrag failure, and unknown directory error.
- `struct hwrm_nvm_flush_input`, `hwrm_nvm_flush_output`, and `hwrm_nvm_flush_cmd_err`: lines 12066-12092 define the flush command request, response header, valid byte, and failure code namespace.
- `struct hwrm_nvm_get_variable_input`, `hwrm_nvm_get_variable_output`, and `hwrm_nvm_get_variable_cmd_err`: lines 12094-12149 define the read-variable command. The input carries `dest_data_addr`, bit/length field `data_len`, `option_num`, up to four indices, `dimensions`, and flags for factory defaults and validation. The output returns `data_len`, `option_num`, a validation flag, and `valid`. Error codes include variable-not-exist, corrupt variable, short length, invalid index, access denied, callback failure, invalid data length, and no memory.
- `struct hwrm_nvm_set_variable_input`, `hwrm_nvm_set_variable_output`, and `hwrm_nvm_set_variable_cmd_err`: lines 12151-12209 define the write-variable command. The input mirrors get-variable but uses `src_data_addr` and adds flags for force flush, encryption mode, and factory default writes. The command-error namespace largely mirrors get-variable but adds action-not-supported and uses shifted numeric values.
- `struct hwrm_nvm_defrag_input`, `hwrm_nvm_defrag_output`, and `hwrm_nvm_defrag_cmd_err`: lines 12211-12241 define a 24-byte defrag request with `NVM_DEFRAG_REQ_FLAGS_DEFRAG`, plus a response and command errors for fail/check-fail.
- `struct hwrm_nvm_get_vpd_field_info_input`, `hwrm_nvm_get_vpd_field_info_output`, and `hwrm_nvm_get_vpd_field_info_cmd_err`: lines 12243-12275 define VPD field query by two-byte `tag_id`, returning a fixed 256-byte `data` payload and `data_len`. Errors include not cached, VPD parse failed, and invalid tag id.
- `struct hwrm_nvm_set_vpd_field_info_input` and `hwrm_nvm_set_vpd_field_info_output`: lines 12277-12298 define VPD field update from `host_src_addr`, `tag_id`, and `data_len`; no command-error struct is visible in this chunk.
- `struct hwrm_nvm_set_profile_input`, `hwrm_nvm_set_profile_output`, `hwrm_nvm_set_profile_cmd_err`, and `hwrm_nvm_set_profile_sb`: lines 12300-12368 define profile programming with `src_data_addr`, option count, flags for force flush/validate only/factory default, profile type `EROCE`, error index reporting, and a 16-byte sideband option descriptor.
- `struct hwrm_selftest_qlist_input` and `hwrm_selftest_qlist_output`: lines 12370-12413 define the query-list command for firmware self-tests. The output reports `num_tests`, available/offline test bitmaps, timeout, eight 32-byte test names, target BER support levels, and `valid`.
- `struct hwrm_selftest_exec_input` and `hwrm_selftest_exec_output`: lines 12415-12454 define self-test execution request/response bitmaps for NVM, link, register, memory, PCIe SerDes, and Ethernet SerDes tests. The response separates `requested_tests` from `test_success`.
- `struct hwrm_selftest_irq_input` and `hwrm_selftest_irq_output`: lines 12456-12473 define a minimal IRQ self-test request/response.
- `struct dbc_dbc`: lines 12475-12512 define an 8-byte doorbell completion/control record with index, epoch, toggle, XID, path, valid/debug bits, and doorbell type values including SQ/RQ/SRQ/CQ/NQ arm variants.
- `struct db_push_start`, `db_push_end`, and `db_push_info`: lines 12514-12565 define 64-bit push-doorbell words and push metadata. These constants encode index, producer-index low/high bits, XID, path/debug bits, and push-start/push-end type values.
- `struct fw_status_reg`: lines 12567-12582 defines a 32-bit firmware status word with ready code and flags for degraded image, recoverable state, crashdump state, shutdown, crashed-without-master, recovering, and manufacturing debug status.
- `struct hcomm_status` and `HCOMM_STATUS_STRUCT_LOC`: lines 12584-12607 define an 8-byte host-communication status block with a signature/version word and firmware-status-location descriptor. The location can point at PCIe config, GRC, BAR0, or BAR1 address spaces, with offset stored in bits 2..31. The fixed structure location is `0x31001F0`.

## Control Flow and Usage Signals

This chunk has no functions, branches, or direct control-flow statements. Runtime control flow is imposed by HWRM consumers that allocate these exact structs, populate fields, send commands, and interpret firmware responses.

Visible in-tree usage confirms several command paths:

- NVM get/set variable structs are used by BNXT devlink parameter code. The driver allocates DMA backing for variable payloads, fills `dest_data_addr` or `src_data_addr`, `data_len`, `option_num`, optional index/dimensions, then sends `HWRM_NVM_GET_VARIABLE` or `HWRM_NVM_SET_VARIABLE`. It treats `NVM_GET_VARIABLE_CMD_ERR_CODE_VAR_NOT_EXIST` as unsupported rather than as a generic transport failure.
- NVM defrag is used during firmware update-area resizing. When NVRAM update-area growth fails with no space, the driver sends `HWRM_NVM_DEFRAG` with `NVM_DEFRAG_REQ_FLAGS_DEFRAG`, then retries allocation.
- Self-test query and execution structs are used by ethtool initialization and self-test execution. The query command discovers firmware-advertised tests and timeout; the execution command sends a bitmap and reads `test_success`.
- Firmware health code maps `HCOMM_STATUS_STRUCT_LOC`, validates `HCOMM_STATUS_SIGNATURE_MASK`/`HCOMM_STATUS_SIGNATURE_VAL`, reads `hcomm_status.fw_status_loc`, and later checks `FW_STATUS_REG_CRASHED_NO_MASTER` to route firmware recovery through OP-TEE.

Request structs follow the common HWRM header prefix of `req_type`, `cmpl_ring`, `seq_id`, `target_id`, and `resp_addr`; response structs follow `error_code`, `req_type`, `seq_id`, `resp_len`, payload, padding, and a final `valid` byte. This chunk depends on earlier command ID definitions such as `HWRM_NVM_SET_PROFILE`, `HWRM_NVM_GET_VPD_FIELD_INFO`, `HWRM_NVM_SET_VPD_FIELD_INFO`, `HWRM_NVM_DEFRAG`, `HWRM_NVM_FLUSH`, `HWRM_NVM_GET_VARIABLE`, `HWRM_NVM_SET_VARIABLE`, `HWRM_SELFTEST_QLIST`, `HWRM_SELFTEST_EXEC`, and `HWRM_SELFTEST_IRQ`.

## State and Binary Layout

The state represented here is firmware-owned or device-doorbell state:

- NVM variable state is addressed by option number plus dimensional indices; get/set commands move variable payloads through host DMA addresses.
- NVM profile state is batched through a host source buffer plus `option_count`, with per-option sideband descriptors in `hwrm_nvm_set_profile_sb`.
- VPD field state is addressed by a two-byte tag id and either returned inline in a 256-byte response buffer or updated from host memory.
- Self-test state is represented by capability bitmaps, offline-test bitmaps, timeouts, and result bitmaps.
- Doorbell state is encoded as packed index/producer-index/XID/path/type fields in 32-bit or 64-bit records, with valid, epoch, toggle, and debug-trace bits.
- Firmware health state is represented by `fw_status_reg` and discoverable via the host communication status structure at `HCOMM_STATUS_STRUCT_LOC`.

The comments specify bit sizes for each struct, and the field order is part of the hardware/firmware ABI. Padding arrays such as `unused_0` and `unused_2` are explicit layout fields and should not be removed or repurposed by hand. Since the file header says it is automatically generated, durable changes should originate in the HSI generator/source specification, not manual edits here.

## Dependencies

The chunk depends on:

- Kernel typedefs and endian annotations for `u8`, `u32`, `u64`, `__le16`, `__le32`, and `__le64`.
- The HWRM request/response framing defined earlier in `hsi.h`.
- Command ID constants defined earlier in the same file.
- Driver-side request helpers outside this header, including `hwrm_req_init`, `hwrm_req_dma_slice`, `hwrm_req_hold`, `hwrm_req_send`, `hwrm_req_send_silent`, `hwrm_req_drop`, and timeout setup helpers.
- Firmware/NVM option constants such as `NVM_OFF_NVM_CFG_VER`, `NVM_OFF_RDMA_CAPABLE`, and related devlink metadata that are not defined in this chunk.
- Doorbell writer/reader code that must apply these masks and shifts consistently with device MMIO ordering rules.
- Firmware health mapping helpers and macros such as `BNXT_FW_HEALTH_WIN_OFF`, `BNXT_FW_HEALTH_REG_TYPE`, and status predicates that interpret `fw_status_reg`.

## Risks and Edge Cases

- The chunk starts in the middle of `hwrm_nvm_install_update_output`. Any chunk merge that treats line 12031 as an independent declaration will miss the struct opening, earlier fields, and earlier result values.
- All multi-byte HWRM fields are little-endian. Consumers that assign host-endian integers directly to `__le16`, `__le32`, or `__le64` fields can send invalid firmware commands or misinterpret responses.
- Several length fields are easy to misread. NVM variable `data_len` is used by consumers as a bit count for options, whereas VPD/profile data lengths are byte-oriented payload lengths. This mismatch is a likely integration bug source.
- The NVM set-variable `flags` byte combines a low force-flush bit, an encryption-mode mask shifted by one, unused bits, and a high factory-default bit. Overwriting the whole byte without masking can unintentionally request factory-default writes or encryption modes.
- `hwrm_nvm_get_vpd_field_info_output.data` is a fixed 256-byte inline buffer. Callers must honor `data_len` and not assume string termination.
- Firmware status discovery relies on `HCOMM_STATUS_SIGNATURE_VAL`; if the signature is absent, consumers fall back to chip-specific status locations. A stale or mismatched generated header can break firmware health polling very early in device bring-up.
- Doorbell masks use both 32-bit `UL` and 64-bit `ULL` constants. Code that stores packed push doorbell values in too-small integer types will truncate XID, producer-index high bits, path, or type fields.
- `valid` fields terminate most response layouts. Consumers generally must not trust response payloads until the HWRM transport has completed and the valid byte is observed according to the driver's response protocol.

## Unresolved Cross-Chunk References

- The beginning of `hwrm_nvm_install_update_output` and its earlier result constants are in the previous chunk.
- Command IDs for all HWRM operations named here are earlier in this file.
- Generic HWRM header structs, TLV definitions, error response structs, and helper macros are earlier in this file.
- The concrete firmware option numbers and devlink parameter tables used with get/set variable commands are outside this chunk.
- There is a sibling generated header, `sources/linux/include/linux/bnxt/hsi.h`, with near-identical symbols and driver usage under `drivers/net/ethernet/broadcom/bnxt`; merged research should clarify whether BNGE-specific consumers exist elsewhere or whether this header tracks the BNXT HSI contract for a related driver.
- The generator/source schema for this auto-generated header is not visible in this chunk, so provenance, versioning, and regeneration procedure remain unresolved.

