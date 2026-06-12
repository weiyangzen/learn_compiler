# Research: sources/linux/drivers/scsi/snic/snic_io.h

## Purpose
This header defines `snic` request allocation and per-I/O bookkeeping formats. It provides scatter-gather descriptor definitions, request-cache categories, command state enum values, request-to-wrapper conversion macros, and prototypes for request initialization/freeing and task-management request creation.

## Important APIs/Data Structures
`struct snic_sg_desc` is the firmware SG element. `struct snic_dflt_sgl` and `struct snic_max_sgl` size the slab-backed request pools. `struct snic_internal_io_state` lives in SCSI command-private storage. `enum snic_ioreq_state` tracks pending, abort, LUN reset, and complete states. `struct snic_req_info` is the driver-owned wrapper linking a SCSI command, host request, DMA response buffer, abort request, reset request, completions, and target ID.

## Control Flow
Request users allocate through `snic_req_init()`, access the embedded firmware request with `rqi_to_req()`, access SG memory with `req_to_sgl()`, queue the request, and eventually release through `snic_req_free()`. Abort and device-reset flows allocate additional task-management host requests through `snic_abort_req_init()` and `snic_dr_req_init()`.

## Dependencies
The header depends on `snic_fwint.h` definitions for `struct snic_host_req`, and on SCSI command-private state supplied by `snic.h`. It assumes request allocations place `struct snic_req_info` immediately before `struct snic_host_req`.

## Integration Points
`snic_io.c` implements the allocation/free helpers. `snic_scsi.c` uses these structures heavily for queuecommand, completion, abort, device reset, host reset, and cleanup paths. `snic_disc.c` uses the same request model for report-target commands.

## Risks
The conversion macros are pointer-layout sensitive: any allocation layout change must preserve `snic_req_info` followed by `snic_host_req`. `snic_internal_io_state.rqi` is declared as `char *` while used as a request-info pointer through macros, which weakens type checking. Request pool type selection must match SG count limits.

## Test/Build Signals
Build coverage checks macro visibility and prototypes. Runtime signals are correct SG DMA mapping/unmapping, absence of use-after-free in abort/reset races, and stable command-private state under tagged SCSI I/O.
