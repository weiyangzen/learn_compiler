# Research: sources/linux/drivers/scsi/aic94xx/aic94xx_task.c

## Purpose

`aic94xx_task.c` is the libsas task execution path for the AIC94xx driver. It translates `sas_task` objects into hardware SCBs for SATA/STP, SMP, and SSP protocols; maps and unmaps DMA buffers; posts ASCBs to the sequencer; and translates done-list completion opcodes back into libsas task status.

## Important APIs and Data Structures

The public entry point is `asd_execute_task(struct sas_task *task, gfp_t gfp_flags)`.

Important internal builders are `asd_build_ata_ascb`, `asd_build_smp_ascb`, and `asd_build_ssp_ascb`, with matching unbuild helpers `asd_unbuild_ata_ascb`, `asd_unbuild_smp_ascb`, and `asd_unbuild_ssp_ascb`.

DMA mapping is handled by `asd_map_scatterlist` and `asd_unmap_scatterlist`. Completion handling is handled by `asd_task_tasklet_complete` and `asd_get_response_tasklet`. Queue accounting uses `asd_can_queue` and `asd_can_dequeue`.

Important structures are `struct sas_task`, `struct asd_ascb`, `struct scb`, `struct sg_el`, `struct done_list_struct`, and `struct task_status_struct`. `data_dir_flags` maps Linux DMA directions to hardware `DATA_DIR_*` encodings.

## Control Flow

`asd_execute_task` first reserves host queue capacity, allocates one ASCB, attaches the `sas_task` through `task->lldd_task` and `ascb->uldd_task`, normalizes STP protocol flags, builds the appropriate SCB by task protocol, and posts the ASCB with `asd_post_ascb_list`.

ATA/STP SCB building selects `CONTROL_ATA_DEV`, `INITIATE_ATAPI_TASK`, or `INITIATE_ATA_TASK`, fills the FIS, ATAPI packet when needed, connection handle, DMA/NCQ/data-direction flags, and scatter-gather list. SMP building maps request and response SG entries and fills an `INITIATE_SMP_TASK`. SSP building fills an SSP frame header, command IU, LUN, CDB, connection handle, data direction, and scatter-gather list.

`asd_map_scatterlist` maps direct buffers or scatterlists. Up to three SG elements fit in the SCB; larger lists allocate a coherent external SG array and use the third embedded element as a link.

On completion, `asd_task_tasklet_complete` increments queue capacity, decodes the done-list opcode into `task->task_status`, fetches response IUs or ATA response FIS data from an EDB when needed, unmaps protocol resources, transitions task state from pending to done, handles the aborted-task completion case, frees the ASCB, and calls `task_done`.

## Dependencies

This file depends on `aic94xx.h`, `aic94xx_sas.h`, and `aic94xx_hwi.h`. It uses libsas task, device, protocol, status, and response helpers, including `sas_ssp_task_response`. It uses DMA mapping APIs through `asd_ha->pcidev->dev` and ASCB/EDB helpers from the aic94xx hardware interface.

It relies on device low-level handles stored in `domain_device->lldd_dev`, port link rate/OOB mode, hashed SAS addresses, and sequencer done-list opcode definitions.

## Integration Points

`asd_execute_task` is the low-level driver queue-command hook used by libsas. It integrates with sequencer posting, the host queue depth counter, DMA mapping, and later task management functions that inspect `task->lldd_task` and ASCB transaction context.

Completion integrates with upper-layer SCSI/SATA/SMP behavior through `task->task_done`, `task_status`, residual counts, response buffers, and SAS task state flags.

## Risks

DMA mapping is protocol-sensitive. STP tasks are assumed to arrive from libata already mapped, while non-STP tasks are mapped in this file; mismatched assumptions can double-map or fail to unmap.

The external SG list path allocates coherent memory and mirrors the first two SG elements in the SCB. Flag or offset mistakes can make firmware stop early or read invalid SG entries.

Completion races with abort handling are managed through task state flags and optional ASCB completions. Incorrect ordering can free an ASCB while TMF code still references it, or call `task_done` for an aborted task.

Done-list opcode translation is nuanced. Some errors mean the command was not delivered, while others mean it reached the target and must be recovered differently by upper layers.

## Test and Build Signals

Build signals include successful compilation against libsas task APIs, DMA helpers, SCB structures, and done-list opcode constants.

Runtime validation should cover SSP SCSI commands with no data, single-buffer data, short SG lists, and long SG lists; STP/ATA DMA and NCQ commands; ATAPI packets; SMP request/response commands; response IU/ATA response buffer handling; queue-full behavior; underrun/overrun reporting; and abort-race completion behavior.
