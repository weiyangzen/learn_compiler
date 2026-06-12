# Research: sources/linux/drivers/scsi/isci/request.c

## Purpose
`request.c` is the main ISCI request implementation. It builds SCU task contexts for SSP, SMP, STP/SATA, ATAPI, PIO, UDMA, NCQ, and task-management requests; drives the request state machine; handles task-context completions and unsolicited frames; maps controller-specific completion codes to libsas task status; and starts I/O through the controller/device layers.

## Important APIs and Data Structures
Public APIs include `req_state_name()`, `sci_request_start()`, `sci_io_request_terminate()`, `sci_request_complete()`, `sci_io_request_event_handler()`, `sci_io_request_frame_handler()`, `sci_io_request_tc_completion()`, `sci_task_request_construct()`, `sci_task_request_construct_ssp()`, `isci_io_request_from_tag()`, `isci_tmf_request_from_tag()`, and `isci_request_execute()`.

The central data structure is `struct isci_request` from `request.h`. It owns request flags, task/TMF pointers, DMA addresses, SCU task-context pointer, post-context command word, inline SGL table, optional saved unsolicited frame index, and protocol-specific SSP/STP buffers. The state machine uses `enum sci_base_request_states`, with protocol substates for STP PIO, STP UDMA, ATAPI, SMP, and SSP task management.

Important helper groups include SGL construction (`to_sgl_element_pair()`, `sci_request_build_sgl()`), SSP IU and task-context construction, SATA/STP task-context construction, DIF insert/strip setup, protocol-specific frame handlers, task-completion decoders, and upper-layer completion translation helpers.

## Control Flow
Request allocation starts from a controller tag through `isci_io_request_from_tag()` or `isci_tmf_request_from_tag()`. `isci_request_execute()` builds the request, then starts it with `sci_controller_start_io()` or, for NCQ recovery, `sci_controller_start_task()`. Build flow calls `sci_general_request_construct()`, validates the remote-node index, clears the hardware task context, maps DMA where needed, and dispatches construction by protocol: SMP, SSP, or STP/SATA.

`sci_request_start()` requires `SCI_REQ_CONSTRUCTED`, writes `task_index`, fills SSP/SMP tag fields when needed, ORs the tag into `post_context`, and enters `SCI_REQ_STARTED`. The started-state enter function immediately selects substates for non-accelerated operations: SSP TMF waits for TC completion then response, SMP waits for a response frame, STP non-data waits for H2D completion then D2H, PIO waits for setup/data frames, UDMA waits for TC completion, and ATAPI sequences through packet/raw/data states. Fully accelerated SSP and NCQ remain in `SCI_REQ_STARTED`.

Task-context completions enter through `sci_io_request_tc_completion()`, which first checks whether the completion implies an upcoming RNC suspend, then dispatches by current request state. Unsolicited frames enter through `sci_io_request_frame_handler()` and are decoded as SSP response IUs, SMP responses, SATA D2H FISes, PIO setup/data FISes, or ATAPI status frames. Completion transitions to `SCI_REQ_COMPLETED`, whose enter action calls either normal I/O completion or TMF completion. Final cleanup releases saved frames, unmaps DMA, updates `sas_task` status, completes controller I/O, marks the request terminated, and calls `ireq_done()`.

Termination moves constructed requests directly to completed with abort status, and active requests to `SCI_REQ_ABORTING`. Aborting sets the SCU task-context abort bit and waits for task-abort completion unless the request was already past the point where immediate completion is safe.

## Dependencies
This file includes `<scsi/scsi_cmnd.h>`, `isci.h`, `task.h`, `request.h`, `scu_completion_codes.h`, `scu_event_codes.h`, and `sas.h`. It depends on controller/device helpers such as `sci_controller_start_io()`, `sci_controller_start_task()`, `sci_controller_continue_io()`, `sci_controller_complete_io()`, `sci_controller_release_frame()`, `sci_controller_copy_sata_response()`, `sci_remote_device_suspend()`, `isci_remote_device_is_safe_to_abort()`, `isci_task_request_complete()`, and `ireq_done()`.

It also depends heavily on libsas/libata/SCSI structures and helpers: `struct sas_task`, `struct scsi_cmnd`, `sas_ssp_task_response()`, `sas_task_abort()`, `sas_protocol_ata()`, ATA FIS fields, SMP request layouts, DMA mapping APIs, scatterlist helpers, `kmap_atomic()`, and protection-information helpers such as `scsi_get_prot_type()` and `scsi_prot_ref_tag()`.

## Integration Points
The request path is the integration hub between libsas tasks and SCU hardware contexts. It consumes RNI and connection data from `isci_remote_device`, port indexes from `isci_port`, controller DMA tables from `isci_host`, protocol structure definitions from `sas.h`, task-context layout from `scu_task_context.h`, and completion/event constants from the SCU headers. Its completion-status mapping determines what libsas sees: good completion, underrun, protocol response, retry, aborted task, open reject, device reset required, or controller-specific error.

RNC integration is explicit in `sci_request_handle_suspending_completions()`, which translates selected task completion codes into `sci_remote_node_context_suspend()` calls. Device error recovery is also integrated through flags such as `IDEV_IO_NCQERROR`, `IREQ_PENDING_ABORT`, `IREQ_COMPLETE_IN_TARGET`, and `SAS_TASK_NEED_DEV_RESET`.

## Risks
This file combines hardware ABI programming, DMA ownership, protocol parsing, and state-machine transitions. Common risks are stale or malformed task-context fields, wrong SGL chaining, incorrect endian swapping of SSP/SMP frames, missed unsolicited-frame release, DMA unmap asymmetry, and incorrect translation of SCU completion aliases. Several normalized SCU codes intentionally share numeric values across protocols, so decoding must consider protocol and state. ATAPI and PIO flows are especially stateful because they recycle task contexts and move data manually. Request termination also depends on RNC suspend state; posting aborts too early can violate hardware requirements, while delaying too long can hang error recovery.

## Test and Build Signals
Build coverage should compile the full ISCI driver against SCSI, libsas, and libata headers. Useful runtime signals include successful SSP read/write with scatter-gather and no-scatter cases, SMP discovery response handling, SATA NCQ and non-NCQ I/O, STP PIO in/out, ATAPI packet commands, DIF read-strip/write-insert cases, TMF request completion, abort while device is suspended, and NCQ recovery via READ LOG EXT. Watch for `dev_warn()` messages reporting wrong request states, leaked frame indexes, DMA mapping failures, task resets requested unexpectedly, and status mismatches between SCU completions and libsas task results.
