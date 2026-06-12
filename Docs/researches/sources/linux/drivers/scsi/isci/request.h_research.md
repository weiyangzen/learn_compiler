# Research: sources/linux/drivers/scsi/isci/request.h

## Purpose
`request.h` declares the ISCI request object, request-state enum, request flags, protocol-specific request storage, and public request APIs. It is the shared contract between the controller, remote-device, task-management, and request implementation code.

## Important APIs and Data Structures
`struct isci_request` is the main request container. It stores bit flags such as `IREQ_COMPLETE_IN_TARGET`, `IREQ_TERMINATED`, `IREQ_TMF`, `IREQ_ACTIVE`, `IREQ_PENDING_ABORT`, `IREQ_TC_ABORT_POSTED`, `IREQ_ABORT_PATH_ACTIVE`, and `IREQ_NO_AUTO_FREE_TAG`. It carries either a `struct sas_task *` or `struct isci_tmf *`, controller/device pointers, DMA addresses, SGL state, task context pointer, SCU status, SCI status, post-context command word, saved unsolicited frame index, and protocol payload storage for SSP or STP.

`struct isci_stp_request` tracks STP PIO state: requested PIO length, status byte, and the current SGL pair/index/offset. `REQUEST_STATES` defines the request state machine from init and constructed through protocol substates, completed, aborting, and final. Inline helpers include `to_ireq()`, `sci_io_request_get_dma_addr()`, `isci_request_access_task()`, `isci_request_access_tmf()`, and `isci_task_is_ncq_recovery()`.

Public function prototypes cover request start/termination/completion, TC completion, event and frame handling, tag-to-request lookup, TMF request construction, SSP task construction, SMP response copying, and execution.

## Control Flow
The header defines the flow contract: callers obtain an `isci_request` from a tag, attach either an I/O task or TMF, construct the hardware task context, start the request, handle frames/completions/events, and complete or terminate it. State names are generated from `REQUEST_STATES` and used by the implementation for validation and diagnostics.

`sci_io_request_get_dma_addr()` computes DMA addresses for fields inside an `isci_request` allocation by adding an offset to `request_daddr`. It asserts the requested virtual address is within the request object, making request memory layout part of the DMA contract.

## Dependencies
The header includes `isci.h`, `host.h`, and `scu_task_context.h`, and it relies on libsas/libata/SCSI types made visible through those headers or including translation units: `struct sas_task`, `struct host_to_dev_fis`, `struct dev_to_host_fis`, `struct ssp_cmd_iu`, `struct ssp_task_iu`, `struct ssp_response_iu`, `enum sas_protocol`, DMA types, scatter-gather constants, and ATA command constants.

## Integration Points
Controller code uses tag lookup and execution APIs. Remote-device code uses start, terminate, abort, and completion signals. Task-management code uses `isci_tmf_request_from_tag()`, `sci_task_request_construct()`, and `sci_task_request_construct_ssp()`. The request object directly embeds protocol command/response buffers and SCU SGL pairs, so it integrates with both libsas data structures and the hardware task-context ABI.

## Risks
`struct isci_request` layout matters for DMA address computation. Moving fields, changing alignment, or resizing embedded buffers can affect hardware-visible addresses. The SGL table size is derived from `SCI_MAX_SCATTER_GATHER_ELEMENTS`; larger I/O patterns require matching scatter-gather limits. The union of SSP and STP protocol storage means code must respect `protocol` and request flags before accessing protocol-specific fields. State enum changes require updates to implementation state tables and `req_state_name()` assumptions.

## Test and Build Signals
Build signals include successful compilation of all request users and no missing protocol type definitions. Runtime validation should cover tag lookup, DMA-address assertions, request state transitions, TMF and I/O paths, NCQ recovery detection, and completion after abort. Any header change should be tested with SSP, SMP, STP/SATA, and TMF operations because all share the same request object.
