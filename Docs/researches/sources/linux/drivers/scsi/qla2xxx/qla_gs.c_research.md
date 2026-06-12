# Research: sources/linux/drivers/scsi/qla2xxx/qla_gs.c

## Purpose

`qla_gs.c` implements Fibre Channel Generic Services and FDMI interactions for the QLogic `qla2xxx` SCSI/Fibre Channel driver. It prepares and submits Common Transport (CT), Simple Name Server (SNS), Fabric Management, and FDMI commands used to discover fabric ports, register the local adapter with fabric services, retrieve remote-port capabilities, and drive the asynchronous fabric scan workflow.

The file covers two adapter families:

- Modern FWI2-capable adapters, which use CT pass-through IOCBs such as `CT_IOCB_TYPE` and `SRB_CT_PTHRU_CMD`.
- Older ISP2100/ISP2200 adapters, which fall back to mailbox-based SNS commands through `qla2x00_send_sns()`.

The core behavioral surface is fabric discovery and registration. Discovery fills switch-info and fabric-scan structures from GS commands such as `GA_NXT`, `GID_PT`, `GPN_ID`, `GNN_ID`, `GFF_ID`, `GFPN_ID`, `GPN_FT`, and `GNN_FT`. Registration publishes local HBA, node, port, FC-4, and symbolic-name information through `RFT_ID`, `RFF_ID`, `RNN_ID`, `RSNN_NN`, and FDMI operations.

## Important APIs and Data Structures

The main public entry points are:

- `qla2x00_prep_ms_iocb()` and `qla24xx_prep_ms_iocb()`: fill legacy MS IOCB or 24xx CT IOCB command descriptors from a `struct ct_arg`.
- `qla2x00_chk_ms_status()`: normalizes IOCB completion and CT accept/reject status into QLA return codes.
- `qla2x00_ga_nxt()`, `qla2x00_gid_pt()`, `qla2x00_gpn_id()`, `qla2x00_gnn_id()`, `qla2x00_gfpn_id()`, and `qla2x00_gff_id()`: synchronous name-server queries for fabric enumeration and port metadata.
- `qla2x00_rft_id()`, `qla2x00_rff_id()`, `qla2x00_rnn_id()`, and `qla2x00_rsnn_nn()`: asynchronous local name-server registrations.
- `qla2x00_fdmi_register()`: high-level FDMI registration sequence for physical and NPIV ports.
- `qla24xx_async_gpsc()`, `qla24xx_async_gffid()`, and `qla24xx_async_gfpnid()`: asynchronous per-port management/name-server queries.
- `qla_fab_async_scan()`, `qla_fab_scan_finish()`, `qla_fab_scan_start()`, and `qla_scan_work_fn()`: asynchronous fabric scan state machine and delayed rescan trigger.

Important local helpers include:

- `qla2x00_prep_ct_req()`, `qla2x00_prep_ct_fdmi_req()`, and `qla24xx_prep_ct_fm_req()`, which initialize CT headers for directory-service, FDMI, and fabric-management subtypes.
- `qla2x00_prep_sns_cmd()` and `qla2x00_sns_*()` helpers, which implement legacy mailbox SNS equivalents of the main CT commands.
- `qla2x00_async_sns_sp_done()`, `qla24xx_async_gpsc_sp_done()`, `qla24xx_async_gffid_sp_done()`, `qla2x00_async_gfpnid_sp_done()`, and `qla_async_scan_sp_done()`, which complete async SRBs, retry or unmap resources, and post follow-up work.
- `qla2x00_hba_attributes()` and `qla2x00_port_attributes()`, which serialize FDMI HBA and port attribute blocks.

Central data structures are `scsi_qla_host_t`, `struct qla_hw_data`, `fc_port_t`, `sw_info_t`, `srb_t`, `struct ct_arg`, `struct ct_sns_pkt`, `struct ct_sns_req`, `struct ct_sns_rsp`, `struct sns_cmd_pkt`, `struct qla_work_evt`, `struct event_arg`, and `struct fab_scan_rp`. The file also relies heavily on embedded fields such as `vha->d_id`, `vha->node_name`, `vha->port_name`, `vha->fabric_node_name`, `vha->scan`, `fcport->ct_desc`, `fcport->rscn_gen`, `fcport->login_gen`, and `ha->isp_ops`.

## Control Flow

For synchronous name-server queries, the flow is consistent:

1. Select CT IOCB mode or legacy SNS mode based on adapter macros such as `IS_QLA2100()` and `IS_QLA2200()`.
2. Prepare the IOCB with request and response DMA addresses and sizes.
3. Prepare a CT request header and command payload.
4. Submit the command with `qla2x00_issue_iocb()` or, for legacy hardware, `qla2x00_send_sns()`.
5. Validate the IOCB and CT response.
6. Copy fabric data into `fc_port_t` or `sw_info_t` entries.

For async registration commands, `qla_async_rftid()`, `qla_async_rffid()`, `qla_async_rnnid()`, and `qla_async_rsnn_nn()` allocate an SRB, allocate coherent request and response buffers, prepare a CT request, fill `sp->u.iocb_cmd.u.ctarg`, and submit the SRB with `qla2x00_start_sp()`. Completion is routed through `qla2x00_async_sns_sp_done()`, which retries failed commands up to three times by posting `QLA_EVT_SP_RETRY`; otherwise it posts `QLA_EVT_UNMAP` or frees buffers directly if work allocation fails.

FDMI registration starts in `qla2x00_fdmi_register()`. The function skips unsupported old or FX adapters, logs into the management server, then chooses a physical-port or NPIV path. NPIV ports register only the port with `RPRT`. Physical ports try FDMI2 `RHBA`, unregister and retry if already registered, then register port attributes with SmartSAN or FDMI2 `RPA`; failures fall back to FDMI1 `RHBA` and `RPA`. FDMI request sizes are computed as attributes are serialized and then written back into the IOCB by `qla2x00_update_ms_fdmi_iocb()`.

The fabric scan path is a staged async state machine. `qla_fab_async_scan()` starts at `FAB_SCAN_START`, allocates one SRB plus request and response buffers, clears `vha->scan.l`, and issues `GPN_FT` for FCP. Completion calls `qla_async_scan_sp_done()`, which parses the response through `qla2x00_find_free_fcp_nvme_slot()`, clears `SF_SCANNING`, and posts either the next scan command or scan finish work. The sequence is FCP `GPN_FT`, FCP `GNN_FT`, optional NVMe `GPN_FT`, optional NVMe `GNN_FT`, then `qla_fab_scan_finish()`. The finish routine deduplicates switch results, ignores local and sibling virtual ports, marks existing ports found or stale, posts new-session work for new WWPNs, and schedules login or deletion work for changed or missing fabric devices.

The per-port async `GFPN_ID` and `GPSC` path chains management queries. `qla24xx_async_gfpnid()` retrieves a fabric port name and completion posts `GPSC` work via `qla24xx_handle_gfpnid_event()` if login and RSCN generations still match. `qla24xx_async_gpsc()` then retrieves supported/current port speed and completion posts IIDMA work through `qla24xx_handle_gpsc_event()`, again gated by generation checks.

## Dependencies

This file includes `qla_def.h`, `qla_target.h`, and `<linux/utsname.h>`. Most types, constants, macros, and external routines come from the local driver headers and other `qla2xxx` modules.

Major driver dependencies include:

- Hardware and adapter capability macros such as `IS_FWI2_CAPABLE()`, `IS_QLA2100()`, `IS_QLA2200()`, `IS_IIDMA_CAPABLE()`, `IS_CNA_CAPABLE()`, `IS_QLA28XX()`, `IS_QLA27XX()`, and related speed-family predicates.
- Firmware operation hooks in `ha->isp_ops`, including `prep_ms_iocb`, `prep_ms_fdmi_iocb`, `fabric_login`, and `fw_version_str`.
- IOCB and SRB submission helpers: `qla2x00_issue_iocb()`, `qla2x00_start_sp()`, `qla2x00_get_sp()`, `qla2x00_init_async_sp()`, `qla2x00_sp_release()`, `qla2x00_rel_sp()`, and `qla2x00_get_async_timeout()`.
- Workqueue and DPC helpers: `qla2x00_alloc_work()`, `qla2x00_post_work()`, `qla2xxx_wake_dpc()`, `qla24xx_post_newsess_work()`, `qla24xx_fcport_handle_login()`, `qla_post_iidma_work()`, and `qlt_schedule_sess_for_deletion()`.
- DMA APIs: `dma_alloc_coherent()` and `dma_free_coherent()`.
- Linux synchronization and work primitives: spinlocks, atomics, completions, delayed work, and krefs.
- Fibre Channel host helpers such as `fc_host_system_hostname()`.

The file depends on many protocol constants and packed structures, including CT command opcodes, FDMI attribute types, SNS command sizes, port-type values, FC-4 type bits, and completion status values.

## Integration Points

The code integrates with the driver discovery loop through `vha->dpc_flags`, `vha->work_lock`, `vha->vp_fcports`, `vha->scan`, and work events such as `QLA_EVT_SCAN_CMD`, `QLA_EVT_SCAN_FINISH`, `QLA_EVT_GFPNID`, `QLA_EVT_GPSC`, `QLA_EVT_SP_RETRY`, and `QLA_EVT_UNMAP`. It is not only a protocol encoder; it actively drives device lifecycle transitions by posting new sessions, login work, deletion work, rescans, and IIDMA speed update work.

It integrates with target-mode behavior through calls such as `qlt_rff_id()` and `qlt_schedule_sess_for_deletion()`. It also respects initiator/NVMe mode settings through `qla_ini_mode_enabled()`, `qla_dual_mode_enabled()`, `vha->flags.nvme_enabled`, and `NVME_PRIORITY()`.

FDMI integration uses management-server login state in `vha->flags.management_server_logged_in` and `vha->mgmt_svr_loop_id`. It publishes information gathered from PCI IDs, VPD fields, firmware version hooks, driver version strings, host name, OS release, local WWNs, fabric WWN, supported link speeds, current link speed, SmartSAN settings, and NPIV state.

The file also integrates with shared diagnostic infrastructure through `ql_dbg()`, `ql_log()`, and `ql_dump_buffer()`, with many logs keyed under discovery debug classes.

## Risks

The highest-risk areas are resource lifetime, stale async completions, and protocol-size accounting.

Async SRBs use coherent DMA buffers and krefs with several completion paths. Most async helpers rely on completion handlers or `qla24xx_sp_unmap()` to free buffers, while some paths free directly when work allocation fails. A missed unmap, double free, or incorrect allocated-size field would leak DMA memory or corrupt state. `qla24xx_async_gffid()` is especially sensitive because it waits synchronously on a completion but still uses the async SRB machinery.

The scan path intentionally reuses one SRB and response buffer across multiple CT commands. It guards scan concurrency with `SF_SCANNING`, posts follow-up work to leave interrupt context, and clears scan flags in several error paths. Any new early return in this area must preserve flag clearing, kref release, and rescan scheduling.

Generation checks protect against stale completions after RSCN, login changes, delete-pending state, authentication-pending state, and chip reset. Removing or bypassing checks against `fcport->rscn_gen`, `fcport->login_gen`, and `base_qpair->chip_reset` could apply old fabric data to a changed session.

Many CT and FDMI requests depend on exact endian conversion, response-size words, attribute-length alignment, and request-size updates. Incorrect sizes can cause fabric rejection, truncated attributes, or command overruns. FDMI attribute construction also writes through `void *entries + size`, so structure layout and alignment assumptions matter.

The file handles fabric responses that may contain too many entries, duplicate NPORT IDs, unsupported commands, reserved domains, self ports, and sibling virtual ports. Changes to filtering or duplicate handling can result in duplicate sessions, missing sessions, or deletion of valid targets.

Some parameters are not fully used in helper bodies. For example, async RFT/RNN helper signatures accept `d_id` or `node_name`, but the request payload uses `vha->d_id` and `vha->node_name` in places. That matches current call sites, but it is a maintenance hazard if these helpers are reused for non-local IDs.

## Test and Build Signals

Build-sensitive signals in this file include use of packed hardware descriptors, unaligned little-endian address stores, big-endian CT payload fields, and adapter-family conditional paths. A useful build check is compiling the `qla2xxx` driver with the relevant kernel configuration that enables SCSI Fibre Channel support, target-mode code if applicable, and NPIV/NVMe FC paths covered by the surrounding driver.

Runtime success signals include:

- Name-server commands return `QLA_SUCCESS` from `qla2x00_chk_ms_status()` and CT responses are `CT_ACCEPT_RESPONSE`.
- `GID_PT`, `GPN_ID`, `GNN_ID`, `GFF_ID`, and `GFPN_ID` populate valid `sw_info_t` entries without falling back to overloaded `GA_NXT` behavior.
- Async registration commands complete through `qla2x00_async_sns_sp_done()` without exhausting retries.
- FDMI registration completes through FDMI2 or falls back cleanly to FDMI1, with already-registered responses handled by unregister-and-retry logic.
- Fabric scan advances through the staged `GPN_FT` and `GNN_FT` sequence, clears `SF_SCANNING`, and reaches `qla_fab_scan_finish()`.
- `qla_fab_scan_finish()` posts new sessions for new ports, schedules deletion for absent ports, and does not repeatedly set `LOOP_RESYNC_NEEDED` except when scan-needed ports remain.
- `GFPN_ID` completion can chain into `GPSC`, and `GPSC` can update `fcport->fp_speed` or disable GPSC support when the fabric reports unsupported command status.

Failure and regression signals include `CS_PORT_LOGGED_OUT` causing loop resync, repeated scan retries reaching `MAX_SCAN_RETRIES`, `QLA_OS_TIMER_EXPIRED` causing all devices to be marked lost, duplicate NPORT ID warnings, unsupported GPSC disabling, FDMI CT reject reason/explanation logs, and WARN paths in unexpected scan states or missing CT buffers.
