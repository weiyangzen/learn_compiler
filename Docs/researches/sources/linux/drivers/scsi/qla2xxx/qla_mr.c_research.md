# Research: sources/linux/drivers/scsi/qla2xxx/qla_mr.c

## Purpose
`qla_mr.c` implements the QLAFX00/iSA-specific portions of the qla2xxx Fibre Channel driver. It covers mailbox command submission, PCI/MMIO setup, firmware readiness and reset recovery, FXDISC discovery IOCBs, SCSI command IOCB construction, response queue processing, interrupt handling, asynchronous event handling, timer-driven health checks, and host/target registration data exchange with firmware.

## Important APIs/Data Structures
- Mailbox operations: `qlafx00_mailbox_command()`, `qlafx00_driver_shutdown()`, `qlafx00_init_firmware()`, `qlafx00_fw_ready()`, and the private `mbx_cmd_32` path move 32-bit FX00 mailbox values through `device_reg_fx00`.
- Initialization and reset APIs: `qlafx00_pci_config()`, `qlafx00_iospace_config()`, `qlafx00_initialize_adapter()`, `qlafx00_soft_reset()`, `qlafx00_abort_isp()`, `qlafx00_reset_initialize()`, and `qlafx00_rescan_isp()`.
- Discovery APIs: `qlafx00_fx_disc()`, `qlafx00_configure_devices()`, and helpers populate `config_info_data`, `port_info_data`, `qlafx00_tgt_node_info`, `ha->gid_list`, `vha->vp_fcports`, and firmware host info structures.
- Runtime/interrupt APIs: `qlafx00_intr_handler()`, `qlafx00_process_aen()`, `qlafx00_timer_routine()`, `qlafx00_enable_intrs()`, and `qlafx00_disable_intrs()`.
- I/O APIs: `qlafx00_start_scsi()`, `qlafx00_tm_iocb()`, `qlafx00_abort_iocb()`, and `qlafx00_fxdisc_iocb()` build request ring entries using the FX00 IOCB layouts from `qla_mr.h`.
- Response handling centers on `sts_entry_fx00`, `multi_sts_entry_fx00`, `abort_iocb_entry_fx00`, `ioctl_iocb_entry_fx00`, and status continuation entries.

## Control Flow
Initialization starts by clearing adapter state, configuring PCI, waiting for firmware readiness from AEN/shadow mailbox registers, saving queue pointers, mapping request/response queue offsets in BAR2, allocating outstanding command storage, and initializing rings. `qlafx00_init_fw_ready()` loops over firmware AEN states, handles pseudo-AEN recovery, may issue driver shutdown or soft reset, and records queue offsets, interrupt codes, and ring lengths once firmware reports `MBA_FW_RESTART_CMPLT` or config-wait state.

Discovery uses `qlafx00_fx_disc()` as a synchronous SRB-backed FXDISC command helper. It allocates request/response DMA buffers according to the requested FXDISC function, starts the SRB, waits for completion, then decodes returned configuration, port info, target node info, or target bitmap data into driver-owned structures. `qlafx00_configure_all_targets()` fetches the bitmap, resolves target IDs into `fc_port_t` entries, updates existing ports, adds new ports, and marks missing devices lost.

I/O submission maps SCSI scatter-gather entries, reserves a request handle, calculates IOCB count, builds a `cmd_type_7_fx00`, emits continuation DSD IOCBs when needed, writes the packet into MMIO request ring memory, updates `req_q_in`, and rings the FX00 host interrupt doorbell. Task management, abort, and FXDISC IOCBs are serialized into their matching FX00 packet formats.

Interrupt handling reads FX00 interrupt status bits under `hardware_lock`. Mailbox completions snapshot mailbox output registers; asynchronous completions read AEN mailboxes and post work; response completions walk the response queue, copy MMIO packets locally, dispatch by entry type, and advance `rsp_q_out`. Status handling includes a fast success path, SCSI residual and sense processing, transport-disrupted mapping for port failures, task-management completion, multistatus completion, and error-triggered ISP abort scheduling.

Timer and recovery flow monitors firmware heartbeat, reset progress, critical-temperature cooldown, and delayed host-info resend. Reset cleanup blocks SCSI requests, marks ports lost, aborts outstanding commands with reset or no-connect status, clears interrupts, and sets FX00-specific recovery DPC bits. AEN processing translates firmware events into loop resync, target detach, link events, or critical-temperature recovery.

## Dependencies
- Local driver definitions and helpers from `qla_def.h`, `qla_mr.h`, `qla_dsd.h`, and shared qla2xxx routines such as SRB allocation, queue initialization, polling, IRQ management, DPC wakeups, and fcport state changes.
- Linux PCI/MMIO, DMA, SCSI mid-layer, Fibre Channel transport, timer, completion, spinlock, kref, and UTS APIs.
- Hardware-specific FX00 register macros and packet formats defined in `qla_mr.h`.

## Integration Points
- Provides FX00-specific function pointers consumed by the broader qla2xxx adapter operations table: PCI configuration, reset, ring configuration, interrupt enable/disable, SCSI start, firmware-ready checks, and opt-in device attributes.
- Integrates with SCSI command completion through `sp->done()`, `scsi_set_resid()`, sense buffers, and request queue outstanding handle tables.
- Integrates with Fibre Channel transport through `fc_host_post_event()`, host WWN/speed attributes, `fc_port_t` discovery state, and lost-device marking.
- Integrates with firmware via mailbox registers, AEN mailbox registers, FXDISC IOCBs, request/response rings, and BAR0/BAR2 MMIO windows.

## Risks
- Hardware register ordering is delicate: missing write barriers, readbacks, or interrupt clears can cause lost mailbox completions, stale queue indices, or repeated interrupts.
- `qlafx00_mailbox_command()` mixes interrupt wait and polling modes; timeout or premature completion mistakes can wedge firmware recovery.
- Discovery relies on firmware-supplied target bitmaps and DMA payload sizes; malformed or stale firmware data can leak into fcport state and cause incorrect target attach/detach.
- Response handling uses firmware handles to index outstanding command arrays; invalid handles trigger abort recovery, but wrong queue/handle composition risks completing the wrong SRB.
- Sense continuation state is single-entry via `rsp->status_srb`; overlapping or malformed continuation packets can leave commands incomplete.
- Critical-temperature and reset-recovery paths abort all outstanding commands and alter loop state, so false positives have broad I/O impact.

## Test/Build Signals
- Compile coverage should include `CONFIG_SCSI_QLA_FC` with FX00 support paths so `qla_mr.h` packet layouts and MMIO accessors type-check.
- Runtime signals are kernel logs tagged through `ql_log`/`ql_dbg`, mailbox timeout messages, firmware-ready success/failure logs, target attach/detach logs, and SCSI command completion status.
- Hardware validation needs mailbox register tests, firmware init/rescan, target discovery, normal SCSI I/O, abort/TMF paths, response continuation sense data, AEN link changes, heartbeat-triggered reset, and critical-temperature recovery.
