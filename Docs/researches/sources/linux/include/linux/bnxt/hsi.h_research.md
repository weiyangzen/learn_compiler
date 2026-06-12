# Research: sources/linux/include/linux/bnxt/hsi.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_f4b9c5c076d0_0001: lines 1-5292
- chunk_81de5868ac7c_0002: lines 5293-11301

## Synthesized Findings

### chunk_f4b9c5c076d0_0001 lines 1-5292

# Chunk Research: chunk_f4b9c5c076d0_0001

Source: `sources/linux/include/linux/bnxt/hsi.h`
Line range: 1-5292

## Scope And Role

This chunk is the first part of Broadcom NetXtreme-C/E `bnxt` HSI header. The file is explicitly marked as automatically generated and defines host/software-visible firmware ABI structures, command numbers, completion formats, bit masks, field encodings, firmware version constants, and DMA buffer layouts for the HWRM control channel. There are no functions or executable algorithms in this range; the "APIs" are C structs and macros that driver code uses to construct little-endian firmware requests, parse responses, process asynchronous completions, configure function resources, configure port PHY/MAC state, and query statistics.

The chunk begins at the include guard and ends in the middle of `struct rx_port_stats_ext`; that statistics structure continues past line 5292 and must be completed by the next chunk before any full-file report treats its layout as complete.

## APIs And Data Contracts

### Common HWRM framing

- `struct hwrm_cmd_hdr` and `struct input` define the standard 16-byte command request prefix: `req_type`, completion ring, sequence id, target id, and response DMA address.
- `struct hwrm_resp_hdr` and `struct output` define the standard 8-byte response prefix: firmware error code, echoed request type, sequence id, and response length.
- `struct hwrm_short_input` provides a compact indirect request form with `SHORT_REQ_SIGNATURE_SHORT_CMD`, a target selector, size, and `req_addr`.
- `struct tlv` and `TLV_TYPE_*` macros describe optional TLV encapsulation, including request/response TLVs, RoCE congestion-control TLVs, and CKV engine security TLVs.
- `struct cmd_nums` is a generated command-number namespace. In this chunk it enumerates core HWRM commands across versioning, function management, port control, queue/VNIC/ring/CFA/stat/FW/debug/NVM/selftest/TFC/SV families, even when the matching request/response structs appear later in this file or in later chunks.
- `struct ret_codes` defines common firmware return codes, including success, invalid parameters, resource access/allocation failures, hot reset states, key errors, TLV encapsulated response, unknown error, and unsupported command.
- `struct hwrm_err_output` is the generic 16-byte error response with `cmd_err` detail and `valid`.
- Global constants define request/response size limits (`HWRM_MAX_REQ_LEN`, `HWRM_MAX_RESP_LEN`), response-valid key, target IDs for BONO/KONG/APE/tools, and HWRM interface version `1.10.3.151`.

### Version and device capability query

- `struct hwrm_ver_get_input` sends the driver's understood HWRM interface major/minor/update values.
- `struct hwrm_ver_get_output` returns 8-bit and 16-bit interface/firmware versions, firmware component names, chip identity, maximum request/response/timeout limits, and many device capability flags such as secure update, short commands, KONG mailbox, 64-bit flow handles, CFA/TruFlow/TFLIB support, secure boot/SOC, and debug token support.

### Completion and async event ABI

- `struct eject_cmpl`, `struct hwrm_cmpl`, `struct hwrm_fwd_req_cmpl`, and `struct hwrm_fwd_resp_cmpl` define completion ring records for stat ejection, HWRM completion, forwarded requests, and forwarded responses.
- `struct hwrm_async_event_cmpl` is the generic async event record. It defines the shared completion type, event id namespace, validity bit, opaque field, timestamp parts, and two event-data words.
- Specialized async completion structs refine event data for link status changes, connection-policy violations, link-speed config changes, reset notification, error recovery, ring monitor messages, VF config changes, default VNIC changes, hardware-flow aging, EEM cache flush request/done, deferred response, echo request, PHC update, PPS timestamp, generic error report, debug buffer producer updates, and HWRM error events.
- Error-report variants encode pause-storm, invalid-signal, NVM, doorbell-drop-threshold, thermal, and dual-data-rate-not-supported subtypes. These mirror the generic error report `event_id` but give meaning to `event_data1` and `event_data2`.

### Function lifecycle, identity, and resource management

- `hwrm_func_reset_*`, `hwrm_func_getfid_*`, `hwrm_func_vf_alloc_*`, `hwrm_func_vf_free_*`, and `hwrm_func_vf_cfg_*` define reset, FID lookup, VF allocation/freeing, and VF resource/identity configuration requests.
- `struct hwrm_func_qcaps_output` is a major capability contract for a function. It exposes resource maxima, MAC address, max VFs/MSI-X, flow/filter capacities, tunnel disable flags, link/partition capabilities, PTP, RoCE, KTLS/QUIC, DBR pacing, LAG, UDCC, host coredump, and many extension bitmaps.
- `struct hwrm_func_qcfg_output` reports current allocation/configuration state: VLAN, flags, MAC, ring/context/VNIC allocations, MTU/MRU, partition bandwidth, KDNET, KTLS/QUIC resources, LAG identifiers, RoCE per-VF maxima, XID partition config, PCIe link width/speed, and DB page details.
- `struct hwrm_func_cfg_input` is the matching configuration request with `flags`, `enables`, and `enables2` masks controlling which fields are active. It can configure MTU/MRU, resource counts, default MAC/VLAN/IP, bandwidth, async event CR, VLAN antispoofing, EVB, multicast filters, cache line size, admin link state, scheduler queue, MPC channels, TPID, KTLS/QUIC, KDNET, DB page size, RoCE per-VF limits, XID partitions, slot number, and PCIe compliance.
- `struct hwrm_func_cfg_cmd_err` gives detailed firmware-side failure causes for function configuration, especially resource asset tests and update failures.
- `hwrm_func_qstats_*`, `hwrm_func_qstats_ext_*`, and `hwrm_func_clr_stats_*` define function-level statistics query/clear contracts.
- `hwrm_func_vf_resc_free_*`, `hwrm_func_drv_rgtr_*`, `hwrm_func_drv_unrgtr_*`, `hwrm_func_buf_rgtr_*`, and `hwrm_func_drv_qver_*` define VF resource release, driver registration/unregistration, request/response/error buffer registration, and peer driver version query contracts.
- Driver registration includes OS type, version, timestamp, forwarded VF request masks, async event forwarding masks, and feature flags such as hot reset, error recovery, master support, strict RSS hash type support, and TF ingress/egress NIC flow modes.

### Backing store and memory provisioning

- `hwrm_func_resource_qcaps_*` and `hwrm_func_vf_resource_cfg_*` describe PF/VF resource reservation limits and strategies for rings, contexts, MSI-X, KTLS, and QUIC key contexts.
- `hwrm_func_backing_store_qcaps_*`, `struct tqm_fp_ring_cfg`, and `hwrm_func_backing_store_cfg_input` implement the legacy backing-store provisioning model. They describe context table maxima, entry sizes, initialization offsets/masks, page sizes, page-table levels, page-directory addresses, and per-table entry counts for QP/SRQ/CQ/VNIC/stat/TQM/MRAV/TIM/TKC/RKC and related resources.
- `hwrm_func_backing_store_cfg_v2_*`, `hwrm_func_backing_store_qcfg_v2_*`, `hwrm_func_backing_store_qcaps_v2_*`, and split-entry helper structs implement a newer type/instance-oriented backing-store model. Types include QP, SRQ, CQ, VNIC, STAT, TQM rings, MRAV, TIM, TX/RX CK, doorbell shadow stores, table scopes, XID partitions, firmware trace regions, and TTX pacing TQM rings.
- Split-entry helper structs (`qpc_split_entries`, `srq_split_entries`, `cq_split_entries`, `vnic_split_entries`, `mrav_split_entries`, `ts_split_entries`, `ck_split_entries`) define how `split_entry_0..3` can be interpreted for typed backing-store capabilities/configuration.

### Error recovery, PTP, DBR pacing, and interface-change state

- `hwrm_error_recovery_qcfg_*` returns host/co-CPU recovery flags, polling and wait periods, firmware health/heartbeat/reset registers, reset register arrays, delays, and recovery count register fields. Address fields embed an address-space selector plus register offset.
- `hwrm_func_echo_response_*` carries echo event data back to firmware.
- PTP-related structs configure/query pin state and usage (`hwrm_func_ptp_pin_qcfg_*`, `hwrm_func_ptp_pin_cfg_*`), configure PPS/frequency/time adjustment (`hwrm_func_ptp_cfg_*`), query PPS/PTM timestamps (`hwrm_func_ptp_ts_query_*`), and configure/query PHC master/secondary failover (`hwrm_func_ptp_ext_cfg_*`, `hwrm_func_ptp_ext_qcfg_*`).
- `hwrm_func_dbr_pacing_qcfg_*` exposes doorbell pacing state, notification enablement, FIFO/register addresses, watermarks, FIFO depth, NQ id, and pacing threshold.
- `hwrm_func_drv_if_change_*` is a driver interface up/down notification and response path for resource/capability/hot-reset changes.

### Port PHY, MAC, PTP, and statistics

- `hwrm_port_phy_cfg_*` configures PHY reset, forced/autoneg link speed, duplex, pause, wirespeed, loopback, preemphasis, EEE, FEC modes, link training, precoding, PAM4 speeds, and extended speeds up to 800G/PAM4 variants.
- `struct hwrm_port_phy_cfg_cmd_err` distinguishes unknown, illegal-speed, and retryable PHY configuration errors.
- `hwrm_port_phy_qcfg_*` reports link state, active FEC and signal mode, current/forced/autoneg speeds, supported speeds, pause, module status, PHY type/media/transceiver package, EEE, partner advertised speeds, transceiver identifier, FEC config, vendor strings, PAM4/ext speed support, link-down reasons, active lanes, and validity.
- `hwrm_port_mac_cfg_*` configures MAC behavior including match-link, COS mapping from VLAN/tunnel/DSCP, PTP RX/TX timestamp capture, OOB WOL, loopback, COS field selection, PTP frequency/phase adjustment, and PTP load control. The output echoes resulting MRU/MTU/IPG/loopback.
- `hwrm_port_mac_ptp_qcfg_*` exposes MAC PTP timestamp access capabilities and register offsets for RX/TX timestamp FIFOs, reference clock, sequence/source/domain fields, and granularity.
- `struct tx_port_stats` and `struct rx_port_stats` define full base port counter DMA layouts for frame-size buckets, good/total/unicast/multicast/broadcast frames, pause/PFC, errors, collisions, EEE, LLFC/HCFC, bytes, and discard/error counters.
- `hwrm_port_qstats_*` queries base port stats via host DMA addresses for TX and RX statistic buffers and returns their sizes plus a cleared flag.
- `struct tx_port_stats_ext` defines extended TX per-COS bytes/packets and PFC duration/transition counters.
- `struct rx_port_stats_ext` begins in this chunk and is incomplete at line 5292. Visible fields include link down/pause events, RoCE pause events, per-COS RX bytes/packets, PFC duration/transition counters, RX bits, threshold/symbol/corrected-bit counters, and discard bytes for COS0-COS3. The rest of this struct is in the next chunk.

## Control Flow Implied By The ABI

1. Driver code allocates a request structure, fills the common HWRM prefix, sets `req_type` to one of the `HWRM_*` command numbers, sets `target_id`, `seq_id`, completion ring, and response DMA address, then submits it to firmware through the bnxt HWRM transport outside this header.
2. Firmware writes a response structure whose first fields match the generic response prefix. Consumers check `error_code`, `seq_id`, `resp_len`, and the final `valid` byte before using command-specific fields.
3. Optional/conditional fields are controlled by request `enables` bitmasks and `flags`; response capability bitmaps gate whether higher-level driver code should issue later commands or interpret later response fields.
4. Async completion handling is event-dispatch oriented: a generic `hwrm_async_event_cmpl` can be parsed first by completion type and `event_id`, then cast/interpreted as the specialized event struct for that event id to decode `event_data1` and `event_data2`.
5. Resource setup flow is capability-driven: function capabilities and resource caps are queried, backing-store capabilities/configuration are exchanged, then function/VF/port configuration commands consume the negotiated limits and mode flags.
6. Statistics flow is DMA-buffer based for port stats: the query request gives host addresses for TX/RX stats buffers, and firmware returns sizes/clear status while filling the buffers according to `tx_port_stats`, `rx_port_stats`, and later extended stat structures.

## State Represented

- HWRM protocol state: command IDs, sequence IDs, target IDs, response length, completion validity, TLV encapsulation, and common return/error codes.
- Firmware and device identity: HWRM, management, netctrl, and RoCE firmware versions/names; active package name; chip number/revision/platform; firmware capability flags and max request/response windows.
- Event state: link, reset, recovery, debug, timestamp, VF, VNIC, flow aging, EEM, and error-report events with timestamps and event-specific payload fields.
- Function state: FID, PF/VF allocation, function resource limits and allocations, default MAC/VLAN/IP, MTU/MRU, partition bandwidth, scheduler/MPC channels, KDNET, KTLS/QUIC counts, RoCE limits, PCIe link details, LAG identifiers, and XID partitioning.
- Driver registration state: driver OS/version metadata, forwarding masks, hot reset/error recovery/master support declarations, and interface-up notifications.
- Backing-store state: host page directories, page sizes, PBL levels, entry counts, context initialization metadata, split entries, exact-count constraints, and next backing-store offsets.
- Error recovery state: firmware health/heartbeat/reset register locations, reset sequences, delays, masks, and recovery counters.
- PTP/PHC state: pin count/usage/enables, PPS/PTM timestamps, time/frequency/phase adjustment, PHC master/secondary FIDs, failover timing, and MAC timestamp register offsets.
- Port link/MAC state: PHY speed/duplex/pause/FEC/autoneg/EEE/loopback/link training/precoding/PAM4 modes, module status, transceiver identifiers, vendor strings, link-down reasons, COS mapping, timestamp capture, and OOB WOL.
- Port statistics state: base TX/RX counters and the beginning of extended per-COS/PFC/error counters.

## Dependencies And Integration Points

- The header depends on Linux fixed-width endian typedefs such as `__le16`, `__le32`, `__le64`, `__be16`, `__be32`, and `u8`; they are not included in this file and must be provided by including Linux headers before or around this generated header.
- It is an ABI contract with Broadcom firmware, so field order, sizes, endian annotations, padding, and `valid` byte placement are externally constrained.
- Driver code elsewhere in the bnxt tree likely uses these structs with HWRM helper routines, DMA allocation, completion-ring parsing, `le*_to_cpu()`/`cpu_to_le*()` conversions, and capability gating.
- The command-number namespace spans the whole generated file. Many `HWRM_*` values listed in this chunk have request/response structs outside this chunk, creating intentional cross-chunk references.
- Port statistics structs are consumed indirectly through DMA buffers addressed by `hwrm_port_qstats_input`; layout mismatches would corrupt interpretation without direct compiler checks at the call site.

## Risks And Edge Cases

- This generated header should not be manually edited. Local changes risk diverging from the firmware HSI generator and silently breaking ABI layout.
- The chunk contains many packed bit-field encodings implemented as masks/shifts on integer fields. Consumers must mask and shift correctly and must convert endianness before applying CPU arithmetic.
- Several request fields are only valid when corresponding `enables` bits are set; setting fields without enables, or enables without initialized fields, can produce firmware errors or unintended configuration.
- Feature flags in `hwrm_ver_get_output`, `hwrm_func_qcaps_output`, and backing-store qcaps outputs should be treated as gates. Issuing commands or interpreting fields without checking support risks unsupported-command or invalid-parameter failures.
- Response structs generally end with `valid`; consumers that read before firmware sets `valid` may observe partially written DMA data.
- Large DMA-address fields (`resp_addr`, page directories, stat host addresses, request/response buffer pages) must be valid for device DMA and correctly aligned/sized according to the queried capabilities.
- The v1 backing-store configuration is large and repetitive; page-size/level encodings differ by table and TQM ring, making copy/paste mistakes likely in any consumer or generator update.
- Multiple speed encodings coexist: legacy speeds, PAM4 speeds, `speeds2`, and `speeds2_ext`. Port logic must not collapse these into a single legacy mask or it can lose 200G/400G/800G capabilities.
- Some errors are command-specific (`hwrm_func_cfg_cmd_err`, `hwrm_port_phy_cfg_cmd_err`); generic error handling loses useful remediation information if it ignores `cmd_err`.
- `struct rx_port_stats_ext` is partial in this chunk. Any research, tests, or generated documentation that derives size/layout from this chunk alone would be incomplete.

## Unresolved Cross-Chunk References

- `struct rx_port_stats_ext` continues after line 5292; the remaining extended RX counters, its closing brace, and subsequent port stats query structures must be resolved in the next chunk.
- Many command IDs in `struct cmd_nums` refer to API structs later than this chunk, including queue, VNIC, ring, CFA, tunnel, stat context, firmware, debug, NVM, selftest, doorbell, and host communication records.
- Later chunks likely define the rest of port statistics (`hwrm_port_qstats_ext_*`, loopback/ECN stats, clear stats), port PHY capabilities and low-level I2C/MDIO/LED/FDR commands, and the command families enumerated but not structurally defined here.
- The actual HWRM transport, request submission, locking, DMA allocation, completion polling, and async event dispatch code is outside this header and must be read in driver source files to connect this ABI to executable control flow.


### chunk_81de5868ac7c_0002 lines 5293-11301

# Chunk Research: chunk_81de5868ac7c_0002

Source path: `sources/linux/include/linux/bnxt/hsi.h`
Line range: 5293-11301

## Scope

This chunk is the second and final slice of the generated Broadcom NetXtreme BNXT HSI header. It contains wire-format C structs and bitfield constants for HWRM firmware commands, hardware statistics layouts, doorbell/status register formats, and the closing include guard. There is no executable C logic in the chunk.

The range starts inside `struct rx_port_stats_ext`, whose opening fields are above line 5293, then continues through complete command families for port, queue, VNIC, ring, CFA filtering/flow offload, statistics, firmware control, forwarding, temperature, WoL, debug/coredump, NVM, self-test, and low-level doorbell/firmware status structures. The file ends at line 11301 with `#endif /* _BNXT_HSI_H_ */`.

## APIs And Data Defined

All visible APIs are ABI data contracts consumed by BNXT-family drivers when constructing HWRM messages or decoding firmware responses:

- Port and PHY commands: extended port statistics query/clear, loopback and ECN statistics, timestamp query, PHY capability query, I2C/MDIO read/write, LED configure/query/capability, PHY FDR statistics, and MAC capability query.
- Queue/DCB commands: port queue configuration query, queue config/query, PFC enable query/config, priority-to-CoS mapping query/config, CoS-to-bandwidth query/config, DSCP capability and DSCP-to-priority mapping, and PFC watchdog timeout capability/query/config.
- VNIC commands: VNIC allocate/update/free/configure, capability query, TPA query/config, RSS config/query, placement modes, and RSS/COS/LB context allocate/free.
- Ring commands: ring allocate/free/reset, interrupt aggregation capability/query/config, and ring group allocate/free.
- CFA and tunnel offload commands: L2 filter allocate/free/config, RX mask setup, tunnel filter allocate/free, VXLAN encapsulation data records, ntuple filter allocate/free/config, decap filter allocate/free, advanced CFA flow allocate/free/info/stats, VFR allocate/free, EEM capability/config/query/operation, advanced flow management capabilities, and tunnel destination port query/allocate/free.
- Statistics commands and layouts: context stats, extended context stats, PCIe stats v1/v2, generic software/hardware stats, and corresponding stat context allocate/free/query/clear commands.
- Firmware and management commands: firmware reset/status/set-time, structured data set/get, livepatch query/apply, forwarded response execution/rejection, async event forwarding, temperature monitoring, and WoL filter/reason query APIs.
- Debug and NVM commands: direct debug read, debug capability/config, crashdump medium config, coredump list/initiate/retrieve, ring info get, log buffer flush, NVM read/write/modify/find/erase/device-info/dir-entry/update/variable/defrag, and self-test query/execute/IRQ.
- Low-level register data: `dbc_dbc`, `db_push_start`, `db_push_end`, `db_push_info`, `fw_status_reg`, `hcomm_status`, and `HCOMM_STATUS_STRUCT_LOC`.

The chunk also defines sentinel flow IDs: `DEFAULT_FLOW_ID`, `ROCEV1_FLOW_ID`, `ROCEV2_FLOW_ID`, and `ROCEV2_CNP_FLOW_ID`.

## Control Flow

There is no direct runtime control flow. The implied control flow is the HWRM request/response protocol:

1. A driver allocates or stack-initializes an input struct whose first fields are almost always `req_type`, `cmpl_ring`, `seq_id`, `target_id`, and `resp_addr`.
2. The driver sets `flags`, `enables`, IDs, DMA addresses, and typed command payload fields.
3. Firmware DMA-writes or otherwise returns an output struct with `error_code`, echoed request metadata, `resp_len`, command results, and a trailing `valid` byte.
4. Optional command-specific error structs decode firmware extended error payloads.

Resource lifecycles are represented by paired command families rather than code in this file: VNIC/ring/context/filter/encap/EEM/tunnel/NVM and WoL resources commonly have allocate or configure operations paired with free, query, or clear operations. Capability query outputs gate later configuration flags in consuming code.

## State And Data Effects

This chunk defines layouts for mutable device and firmware state but does not mutate state itself.

- Port/PHY state includes counters, FEC/ECN data, timestamping, link/PHY capability bits, LED state, loopback support, I2C/MDIO transceiver access, and PHY FDR windows.
- Queue state covers queue service profiles, PFC/watchdog bits, priority-to-CoS mapping, bandwidth shaping, DSCP mappings, and queue names/profile types.
- VNIC state covers default VNIC selection, VLAN stripping, BD stall, RoCE modes, MRU, ring group bindings, RSS hash key/table DMA addresses, TPA/GRO aggregation flags, placement/HDS modes, and RSS context IDs.
- Ring state covers ring type, backing page table address, length, completion/notification rings, interrupt/coalescing parameters, arbitration, bandwidth limits, stat contexts, DPI, push-buffer index, and reset consumer indices.
- CFA state covers L2/tunnel/ntuple/decap filters, flow IDs/handles, flow counters, action flags, encapsulation records, VXLAN header encoding, mirror VNICs, EEM contexts, and tunnel destination port ownership.
- Firmware/NVM/debug state includes reset and livepatch controls, structured LLDP/DCBX-like data, crashdump/coredump buffers, NVM directory and package updates, NVM variable dimensions/encryption flags, self-test masks, and health/status register locations.

All multi-byte wire fields use explicit endianness types such as `__le16`, `__le32`, `__le64`, `__be16`, and `__be32`; raw byte arrays and packed nested structs are part of the ABI surface.

## Dependencies

- Type dependencies come from earlier lines in this header or kernel headers included before it: `u8`, `u32`, `u64`, `__le16`, `__le32`, `__le64`, `__be16`, `__be32`, and `__packed`.
- Consumers include BNXT Ethernet and RDMA code. Visible references include `sources/linux/drivers/net/ethernet/broadcom/bnxt/bnxt.c`, `sources/linux/drivers/net/ethernet/broadcom/bnxt/bnxt_ethtool.c`, `sources/linux/drivers/net/ethernet/broadcom/bnxt/bnxt_sriov.c`, `sources/linux/drivers/fwctl/bnxt/main.c`, and `sources/linux/drivers/infiniband/hw/bnxt_re/roce_hsi.h`.
- The sibling generated header `sources/linux/include/linux/bnge/hsi.h` carries similar HWRM contracts for the BNGE driver, but its line numbers and some command coverage differ.
- Many fields contain host DMA addresses (`resp_addr`, `*_host_addr`, `host_src_addr`, `host_dest_addr`, `src_data_addr`, `dest_data_addr`, page table addresses). Correct DMA mapping, buffer length, and device access permissions are enforced by callers, not by this header.
- Command IDs, common response semantics, base include guard, and earlier HWRM structures are outside this chunk but are required for complete protocol use.

## Risks And Invariants

- ABI layout is the central invariant. Field order, width, padding arrays, struct size comments, and trailing `valid` bytes must match firmware exactly.
- Endianness is mixed intentionally. Control-plane HWRM fields are mostly little-endian, while packet/header fields in VXLAN, ntuple, decap, and flow matching structures include big-endian network-order fields.
- `enables` masks determine whether optional fields are meaningful. Setting payload fields without matching enable bits, or enabling fields with uninitialized payload data, can silently misconfigure firmware.
- `flags` fields often contain packed enums and bit masks. Consumers must apply the `_MASK` and `_SFT` constants rather than treating all flags as independent booleans.
- DMA-backed command buffers require size agreement. Query commands such as port, loopback, ECN, PCIe, generic, structured-data, NVM, WoL pattern, coredump, and RSS table/key operations expose host addresses and lengths that can cause truncation, stale data, or device DMA faults if mismatched.
- Firmware resource IDs are stateful. VNIC IDs, ring IDs, ring group IDs, filter IDs, flow handles, stat contexts, RSS contexts, tunnel destination port IDs, and NVM directory indices must be paired with the right allocate/free/query sequence in callers.
- Some response payloads are very large or array-based, such as `hwrm_cfa_flow_info_output`, `pcie_ctx_hw_stats_v2`, `hwrm_port_phy_fdrstat_output`, and self-test names. Copying or stack allocation decisions in consumers need to respect these sizes.
- This is generated-style hardware contract data. Manual edits risk diverging from firmware and from generated sibling headers.

## Unresolved Cross-Chunk References

- The range begins at line 5293 inside `struct rx_port_stats_ext`; its declaration and earlier fields are in the previous chunk.
- The header preamble, include guard opening, base command numbers, common HWRM definitions, and earlier port/stat structures are outside this chunk.
- `req_type` numeric values are not visible in these structs; callers must use definitions from earlier in the header or companion command setup helpers.
- The exact send path, locking, DMA mapping, and error propagation live in BNXT/BNGE/RDMA driver code, not in this header.
- Line 11301 closes the entire header, so there is no following source chunk for this file after `hcomm_status` and `HCOMM_STATUS_STRUCT_LOC`.

