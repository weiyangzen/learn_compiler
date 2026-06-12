# Research: sources/linux/drivers/scsi/libsas/sas_task.c

## Purpose
Translates SSP response information units into libsas task status fields for completed SAS tasks.

## Important APIs/Data Structures
The single exported API is `sas_ssp_task_response`. It consumes `struct ssp_response_iu` and updates `struct task_status_struct` inside a `struct sas_task`. Important fields are `resp`, `stat`, `buf_valid_size`, `buf`, `datapres`, `status`, `resp_data`, `sense_data_len`, and `sense_data`.

## Control Flow
The function marks the task response as `SAS_TASK_COMPLETE`, then switches on `iu->datapres`. With no data it copies the SSP status byte. With response data it uses response byte 3 as the task status. With sense data it sets `SAS_SAM_STAT_CHECK_CONDITION`, clamps the copied sense size to `SAS_STATUS_BUF_SIZE`, copies sense bytes, and warns if the IU status was not `SAM_STAT_CHECK_CONDITION`. Unknown or corrupt data-present values are treated as check condition.

## Dependencies
Depends on `sas_internal.h`, kernel utility headers, exported symbol support, public SAS/libsas headers, big-endian conversion via `be32_to_cpu`, and device warning logging.

## Integration Points
Low-level SAS drivers call this helper when decoding SSP completions before libsas completion paths in `sas_scsi_host.c` translate task status into SCSI command results. Sense-buffer content copied here is later moved into `scsi_cmnd->sense_buffer` by `sas_end_task`.

## Risks
The response-data interpretation assumes the SSP response IU layout, especially `resp_data[3]`. Incorrect clamping or length conversion would overrun the task status buffer or truncate valid sense data. Treating unknown `datapres` as check condition is conservative but may hide malformed transport responses behind generic SCSI error handling.

## Test/Build Signals
Build signals are minimal: the file should compile and export `sas_ssp_task_response`. Runtime tests should feed no-data, response-data, sense-data, and invalid `datapres` completions and verify resulting `task_status` fields, sense copy size, and the warning for sense data paired with a non-check-condition status.
