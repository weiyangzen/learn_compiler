# Research: sources/linux/drivers/scsi/isci/sas.h

## Purpose
`sas.h` provides driver-local SAS/SATA protocol structure definitions and constants that the ISCI request path uses to build and decode protocol frames. Several comments note that these definitions would ideally live in common SCSI/SAS headers, but this driver carries the local definitions it needs.

## Important APIs and Data Structures
The header defines SATA FIS type constants such as `FIS_REGH2D`, `FIS_REGD2H`, `FIS_SETDEVBITS`, `FIS_DMA_ACTIVATE`, `FIS_DMA_SETUP`, `FIS_PIO_SETUP`, and `FIS_DATA`. It defines `SSP_RESP_IU_MAX_SIZE` as the maximum SSP response IU buffer size used by `struct isci_request`.

Protocol structures include `struct ssp_cmd_iu`, `struct ssp_task_iu`, `struct smp_req_phy_id`, `struct smp_req_conf_rtinfo`, `struct smp_req_phycntl`, `struct smp_req`, and `struct sci_sas_address`. The SSP and SMP structures are packed to match wire protocol layout.

## Control Flow
This header has no runtime control flow. Its constants and structures are used by request construction and frame-handling paths. For example, SSP command and task IUs are filled before posting a task context, SMP request headers are inspected to adjust legacy request lengths, and FIS type constants drive the STP/ATAPI frame state machines.

## Dependencies
The only direct include is `<linux/kernel.h>`, but users rely on Linux fixed-width types and protocol structures from SAS/SATA code. The packed layouts are consumed by `request.c` alongside libsas and libata structures.

## Integration Points
`request.c` embeds `struct ssp_cmd_iu`, `struct ssp_task_iu`, and SSP response buffers in `struct isci_request`. It compares unsolicited SATA frames against the FIS constants and casts SMP request buffers to `struct smp_req`. The SCU task-context setup uses the size and layout of SSP IUs to program command IU lengths and command buffer DMA addresses.

## Risks
These are protocol ABI definitions. Incorrect packing, field widths, or sizes can corrupt wire frames or cause the SCU hardware to DMA the wrong data. The `ssp_cmd_iu` structure only includes a 16-byte CDB field and the request code sets `add_cdb_len` to zero, so commands with longer CDBs would need careful review. `struct sci_sas_address` does not match the common libsas byte-array representation, as noted by the local comment.

## Test and Build Signals
Build validation should catch users expecting missing fields or mismatched sizes. Runtime signals include successful SSP command execution, SSP task management, SMP discovery/configuration, and SATA FIS decoding. Protocol-level failures such as unexpected FIS type, malformed SMP response, or bad SSP response data may indicate layout or endian issues in these definitions.
