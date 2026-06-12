# Research: sources/linux/drivers/scsi/elx/efct/efct_lio.c

## Purpose

`efct_lio.c` integrates the EFCT FC target driver with Linux target core (LIO). It registers target fabric templates, implements configfs WWN/TPG/NPIV operations, creates and removes target sessions for FC initiators, translates received FCP commands and TMFs into `se_cmd` operations, maps backend scatterlists to EFCT SGLs, and sends data/status/TMF responses through `efct_scsi.c`.

## Important APIs/Data Structures

- Fabric registration: `efct_scsi_tgt_driver_init()` and `efct_scsi_tgt_driver_exit()` register/unregister `efct_lio_ops` and `efct_lio_npiv_ops`.
- Device lifecycle: `efct_scsi_tgt_new_device()`, `efct_scsi_tgt_del_device()`, `efct_scsi_tgt_new_nport()`, `efct_scsi_tgt_del_nport()`.
- Initiator/session lifecycle: `efct_scsi_new_initiator()`, `efct_lio_setup_session()`, `efct_scsi_del_initiator()`, `efct_lio_remove_session()`, and `efct_session_cb()`.
- Command entry points: `efct_scsi_recv_cmd()` and `efct_scsi_recv_tmf()`.
- Target-core operation callbacks: `efct_lio_write_pending()`, `efct_lio_queue_data_in()`, `efct_lio_queue_status()`, `efct_lio_queue_tm_rsp()`, `efct_lio_aborted_task()`, `efct_lio_release_cmd()`, `efct_lio_close_session()`.
- Configfs helpers: WWN parsing/formatting, nport/vport/TPG create and drop functions, enable attributes, and TPG attribute macros.
- Core embedded structures come from `efct_lio.h`: `struct efct_scsi_tgt`, `struct efct_node`, `struct efct_scsi_tgt_io`, `struct efct_lio_nport`, `struct efct_lio_vport`, and `struct efct_lio_tpg`.

## Control Flow

At driver-fabric init, target templates are registered for physical EFCT ports and NPIV ports. Per device, `efct_scsi_tgt_new_device()` captures max SGE/SGL values, initializes watermarks and vport list state, and creates a single ordered workqueue for session operations. Configfs creation paths bind WWPNs to an EFCT device, create nport/vport objects, create TPGs, and enable or disable physical/NPIV ports by calling xport or EFC vport functions.

When an EFC node becomes an initiator, `efct_scsi_new_initiator()` queues work to `efct_lio_setup_session()`. That worker picks a vport TPG or physical TPG, formats the initiator WWPN, calls `target_setup_session()`, initializes an `efct_node` through `efct_session_cb()`, stores it in `efct->lookup`, completes EFC session registration, and recalculates the IO high watermark. Deletion queues `efct_lio_remove_session()`, removes lookup state, stops and waits for target session commands, removes the session, releases the node kref, and recalculates watermarks.

Incoming FCP commands enter at `efct_scsi_recv_cmd()`. It clears `tgt_io`, records LIO state bits, increments target IO count, maps EFCT command flags to target-core task attributes and DMA direction, initializes a `se_cmd` with `target_init_cmd()`, prepares it with the CDB, and submits it. Target core later calls `write_pending()` for writes, `queue_data_in()` for reads, or `queue_status()` for status-only/error responses. Data movement maps `cmd->t_data_sg`, chunks the mapped scatterlist to `io->sgl_allocated`, calls `efct_scsi_recv_wr_data()` or `efct_scsi_send_rd_data()`, and continues through `efct_lio_datamove_done()` until all segments are transferred.

Responses are sent via `efct_lio_send_resp()` or `efct_lio_queue_status()`, which build `struct efct_scsi_cmd_resp` and call `efct_scsi_send_resp()`. TMFs enter through `efct_scsi_recv_tmf()`, map EFCT TMF enums to target-core TMR functions, call `target_submit_tmr()`, then `efct_lio_queue_tm_rsp()` maps target-core TMR responses back to EFCT/FCP response codes.

## Dependencies

This file depends on Linux target-core APIs (`target_register_template()`, `core_tpg_register()`, `target_setup_session()`, `target_init_cmd()`, `target_submit()`, `target_submit_tmr()`, `transport_generic_free_cmd()`, `target_stop_session()`, and related helpers), configfs, scatterlist DMA mapping, xarray lookup, ordered workqueues, FC transport vports, and EFCT/EFC functions for node, nport, and vport lifecycle.

## Integration Points

- `efct_unsol.c` calls `efct_scsi_recv_cmd()` and `efct_scsi_recv_tmf()` after parsing unsolicited frames.
- `efct_scsi.c` provides data/status/TMF/abort submission and completion callbacks used by this file.
- `efct_xport.c` initializes and tears down target device state and port online/offline control.
- `efct_io.c` and `efct_scsi.c` manage `struct efct_io` lifetime after target-core release callbacks.
- EFC discovery/session code invokes initiator add/delete hooks and receives async completion calls.

## Risks

- Session setup/removal is asynchronous and serialized on a global `lio_wq`; shutdown must flush it before freeing dependent objects.
- Data movement is chunked by available EFCT SGL entries; off-by-one errors in `cur_seg`, `seg_cnt`, or `transferred_len` can corrupt transfers.
- DMA mapping must be unwound on every completion/error path; `seg_map_cnt` guards unmap but must stay accurate.
- Target-core krefs and EFCT IO krefs meet in `release_cmd()`, abort, and session teardown paths.
- TPG/vport configfs paths allocate several coupled objects and must unwind FC vports and list entries correctly.
- `target_submit_prep()` failure in `efct_scsi_recv_cmd()` returns without local cleanup in this snapshot, which deserves review.

## Test/Build Signals

Build should include target-core and FC transport support. Runtime signals include successful `target_register_template()` for `efct` and `efct_npiv`, configfs nport/TPG creation, portal enable/disable, session setup/removal, read/write/status command completion, TMF response completion, abort stress without leaked sessions or IOs, and correct decrement of `ios_in_use` in release paths.
