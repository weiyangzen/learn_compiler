# Research: sources/linux/drivers/scsi/mpi3mr/mpi3mr_app.c

## Purpose
Implements the mpi3mr user-management surface: host diagnostic buffer allocation/post/release/trigger handling, BSG driver commands, BSG MPI passthrough commands, persistent event log enable/abort helpers, log-data caching, BSG device registration, and SCSI host/device sysfs attributes.

## Important APIs/Data Structures
Key exported functions are `mpi3mr_alloc_diag_bufs`, `mpi3mr_issue_diag_buf_post`, `mpi3mr_post_diag_bufs`, `mpi3mr_issue_diag_buf_release`, `mpi3mr_global_trigger`, `mpi3mr_scsisense_trigger`, `mpi3mr_event_trigger`, `mpi3mr_reply_trigger`, `mpi3mr_refresh_trigger`, `mpi3mr_release_diag_bufs`, `mpi3mr_set_trigger_data_in_hdb`, `mpi3mr_set_trigger_data_in_all_hdb`, `mpi3mr_hdbstatuschg_evt_th`, `mpi3mr_diag_buffer_for_type`, `mpi3mr_app_save_logdata_th`, `mpi3mr_bsg_init`, and `mpi3mr_bsg_exit`.

Important internal helpers include `mpi3mr_alloc_trace_buffer`, `mpi3mr_process_trigger`, `mpi3mr_bsg_pel_abort`, `mpi3mr_bsg_verify_adapter`, HDB BSG handlers for refresh/upload/repost/query, log-data and PEL handlers, target-info/change-count/adapter-reset/adapter-info handlers, `mpi3mr_bsg_process_drv_cmds`, `mpi3mr_bsg_build_sgl`, `mpi3mr_get_nvme_data_fmt`, `mpi3mr_build_nvme_sgl`, `mpi3mr_build_nvme_prp`, `mpi3mr_map_data_buffer_dma`, `mpi3mr_bsg_process_mpt_cmds`, and `mpi3mr_bsg_request`.

The file uses `struct diag_buffer_desc`, `struct trigger_event_data`, `struct mpi3mr_buf_map`, `struct dma_memory_desc`, `struct mpi3mr_bsg_packet`, BSG UAPI command payload structures, `struct mpi3_request_header`, MPI diagnostic buffer request structures, PEL request/reply structures, NVMe encapsulated request structures, and SCSI target/device private data.

## Control Flow
Diagnostic buffer allocation reads driver page 1 for preferred trace/firmware HDB sizes, falls back to defaults on failure, and retries smaller allocations down to minimum sizes. Trace buffers can be contiguous or segmented depending on controller support; segmented trace allocation builds a DMA list plus per-segment DMA pool pages. Posting and releasing HDBs serialize through `mrioc->init_cmds`, send MPI diagnostic post/manage admin requests, wait for completion, check IOC status, and update local HDB status.

Trigger flow refreshes driver page 2, caches trigger elements, sets booleans for reply/event/SCSI-sense trigger presence, and then compares runtime global, sense, event, or reply data against cached trigger settings under `trigger_lock`. Matching triggers queue HDB trigger events and mark trace, firmware, or snapdump trigger activity to avoid duplicate releases. Diagnostic buffer status-change events update HDB state and trigger metadata.

BSG driver-command flow starts at `mpi3mr_bsg_request`, switches on driver versus MPI passthrough command type, verifies the adapter ID against the global list, and serializes most commands with `mrioc->bsg_cmds.mutex`. Driver opcodes return adapter info, reset the adapter, list target mappings, return topology change count, enable or read log-data cache, enable PEL wait handling, and query/upload/repost/refresh HDBs.

MPI passthrough flow copies BSG request/reply payloads into temporary buffers, validates the UAPI buffer-entry list, enforces transfer-size and SMP limits, maps data buffers onto preallocated IOCTL DMA descriptors, builds normal MPI SGEs or NVMe PRP/SGL pointers, optionally blocks target I/O for task-management commands, posts the admin request with the reserved BSG host tag, waits for completion or timeout, copies reply/sense/data-in buffers back to the BSG reply payload, and triggers target reset or controller reset on timeout.

Initialization flow for BSG creates a child device named `mpi3mrctl%u` under the SCSI host and registers a BSG queue with transfer limits. Sysfs flow exposes host attributes for firmware version, firmware queue depth, request/reply queue counts, reply queue-full count, logging level, adapter state, and firmware fault count, plus device attributes for SAS address, device handle, persistent ID, and SATA NCQ priority support/enable.

## Dependencies
Depends on `mpi3mr.h`, Linux `bsg-lib`, UAPI `scsi_bsg_mpi3mr.h`, DMA coherent allocation and pools, scatterlist copy helpers, SCSI host/device helpers, PCI fields, completions, mutexes, spinlocks, atomics, and MPI config/admin helper functions declared elsewhere in the driver. It also depends on MPI tool, IOC, transport, SAS, NVMe, and driver page definitions included through `mpi3mr.h`.

## Integration Points
Firmware/admin integration occurs through `mpi3mr_admin_request_post`, `mpi3mr_check_rh_fault_ioc`, `mpi3mr_soft_reset_handler`, `mpi3mr_issue_tm`, `mpi3mr_pel_get_seqnum_post`, and config page helpers for driver pages 1 and 2. Topology integration uses the global `mrioc_list`, `tgtdev_list`, target-device krefs, SCSI target private data, and `change_count`. Event integration uses `event_counter`, HDB status-change events, log-data event caching, and trigger event creation through `mpi3mr_hdb_trigger_data_event`.

User-space integration is through the BSG node and UAPI packet formats, with separate driver command and MPI passthrough paths. SCSI/sysfs integration is through `mpi3mr_host_groups` and `mpi3mr_dev_groups`, exported for host/device registration elsewhere in the driver.

## Risks
The BSG MPI passthrough path is high risk because it accepts user-provided buffer layouts and MPI requests. It must keep payload lengths, buffer-entry offsets, DMA descriptor counts, PRP page alignment, SGE modifier bits, and reply/sense copy-back lengths consistent. Missing a mutex unlock or cleanup path would block further BSG commands or leak DMA/temporary memory; the function has many early-exit branches.

Diagnostic buffer handling is stateful across firmware, reset, BSG, and event paths. Incorrect status transitions can allow upload of an active buffer, repost of an invalid buffer, or duplicate release triggers. Segmented trace allocation needs exact cleanup of segment pool, list memory, and descriptor state on partial failure. Trigger handling assumes driver page 2 is cached and stable under `trigger_lock`; stale trigger booleans or missing page refreshes could suppress captures.

Timeout behavior is intentionally disruptive: MPI passthrough timeouts may issue target reset for SCSI/NVMe commands and then controller reset if still incomplete. Tests should verify that command state, blocked target I/O, PRP memory, and BSG mutex state are always restored.

## Test/Build Signals
Build with `CONFIG_SCSI_MPI3MR` and BSG support. Runtime signals should include successful creation/removal of `mpi3mrctlN`, correct host and device sysfs output, writable logging level and NCQ priority behavior, BSG adapter info/reset/target-info/change-count/logdata/PEL/HDB operations, valid MPI passthrough for management, SMP, SCSI task management, and NVMe PRP/SGL formats, HDB query/upload/repost/refresh, diagnostic buffer status-change event handling, and timeout/reset paths. DMA API debugging, KASAN, lockdep, sparse endian checks, and fault injection around allocation/admin completion paths are especially useful.
