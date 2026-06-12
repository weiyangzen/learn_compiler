# Research: sources/linux/include/linux/qed/storage_common.h

## Purpose
This header describes shared QED storage-offload firmware layouts for SCSI-oriented protocols such as iSCSI and FCoE. It defines queue, descriptor, SGE, initialization, and termination data exchanged with firmware.

## Important APIs/data structures
Constants cover SCSI command queues, BDQ resource IDs, BDQ ring sizing, slow-SGL threshold, and common SCSI opcodes. Key structures include `iscsi_drv_opaque`, `scsi_opaque`, `scsi_bd`, `scsi_bdq_ram_drv_data`, `scsi_sge`, `scsi_cached_sges`, `scsi_drv_cmdq`, `scsi_init_func_params`, `scsi_init_func_queues`, `scsi_sgl_params`, `scsi_terminate_extra_params`, and `scsi_tqe`. `enum scsi_sgl_mode` distinguishes slow and fast SGL formats.

## Control flow
The control flow is firmware-driven. Driver initialization fills `scsi_init_func_params` and `scsi_init_func_queues`; command and buffer queues use descriptors and producer fields; SGL parameters describe payload placement; termination parameters report pending CQ/CMDQ counts.

## Dependencies
The file relies on QED base types such as `struct regpair`, `NUM_OF_GLOBAL_QUEUES`, and `BIT()`, plus Linux endian integer typedefs. Most fields are explicitly little-endian, reflecting firmware ABI.

## Integration points
Storage protocol drivers and QED firmware ramrods use this header for common SCSI offload queue setup. BDQ definitions integrate receive, immediate-data, and task queues, while opcode constants support command classification.

## Risks
Because these structures are hardware-visible, padding, endian handling, and array sizing are sensitive. Queue validity bit masks and shifts must match firmware exactly. The comment mentioning two BDQ IDs is stale against `BDQ_NUM_IDS == 3`, so readers must trust the macros over the prose.

## Test/build signals
Build signals include successful QED storage-offload consumers. Runtime coverage should exercise function initialization, BDQ/CMDQ flow-control thresholds, slow and fast SGL paths, and connection termination with outstanding queue entries.
