# Research: sources/linux/drivers/scsi/aic94xx/aic94xx_sas.h

## Purpose

`aic94xx_sas.h` defines the wire-format and shared-memory structures used by the AIC94xx SAS/SATA sequencers. It describes device descriptor blocks, SCB layouts, scatter-gather elements, done-list entries, PHY state, opcodes, completion codes, nexus constants, and timing defaults.

The file is the main format contract between libsas-facing driver code, the host adapter memory layout, and the controller firmware.

## Important APIs and Data Structures

Important DDB structures include `asd_ddb_ssp_smp_target_port`, `asd_ddb_stp_sata_target_port`, `asd_ddb_init_port`, `asd_ddb_sata_tag`, `asd_ddb_sata_pm_table`, `asd_ddb_sata_pm_port`, and `asd_ddb_seq_shared`. These describe target/initiator ports, SATA tag lookup, port multiplier state, and DDB 0 shared sequencer state.

SCB-related structures include `sg_el`, `scb_header`, `initiate_ssp_task`, `initiate_ata_task`, `initiate_smp_task`, `control_phy`, `control_ata_dev`, `empty_scb`, `initiate_link_adm`, `copy_memory`, `abort_task`, `clear_nexus`, `initiate_ssp_tmf`, `send_prim`, `ssp_targ_get_data`, and the top-level `struct scb` union. Important opcode macros include `INITIATE_SSP_TASK`, `INITIATE_ATA_TASK`, `INITIATE_SMP_TASK`, `CONTROL_PHY`, `CLEAR_NEXUS`, and `SCB_ABORT_TASK`.

Completion state is represented by `struct done_list_struct` and done-list opcode macros such as `TC_NO_ERROR`, `TC_SSP_RESP`, `TC_ATA_RESP`, `TF_OPEN_REJECT`, `TA_I_T_NEXUS_LOSS`, and `TC_TASK_CLEARED`. PHY runtime state is represented by `struct asd_phy`, which embeds `struct asd_sas_phy`, hardware descriptors, identify buffers, and received-frame storage.

## Control Flow

This header has no executable control flow. Its structures are populated and consumed by implementation files. `aic94xx_task.c` builds SSP, ATA, and SMP SCBs from `sas_task` objects, maps data into `sg_el` arrays, and decodes done-list opcodes into task status. `aic94xx_tmf.c` builds `abort_task`, `clear_nexus`, and `initiate_ssp_tmf` SCBs for error recovery. `aic94xx_scb.c` builds `control_phy` and `empty_scb` flows for link management and event buffers.

The firmware writes `done_list_struct` entries, and the driver interprets those completion opcodes to decide whether a command completed, underrun/overrun occurred, a response IU must be fetched from an empty data buffer, or recovery is required.

## Dependencies

The file includes `<scsi/libsas.h>` and relies on libsas protocol structures such as `ssp_frame_hdr`, `ssp_command_iu`, `ssp_tmf_iu`, `xfer_rdy_iu`, `host_to_dev_fis`, and SAS link/PHY definitions. It also relies on kernel fixed-width and endian-annotated types.

The packed layout and endian annotations are dependencies in their own right: the firmware expects exact 64-byte DDBs, 128-byte SCBs, little-endian SCB fields where specified, and big-endian SAS addresses or tags in SAS protocol fields.

## Integration Points

This header integrates with all major aic94xx functional paths: task execution, task management, sequencer initialization, DDB setup, PHY control, empty-buffer event processing, and response decoding.

The constants also connect to libsas semantics. For example, task builder code maps DMA directions to `DATA_DIR_*`, TMF code selects `NEXUS_*` values for clear-nexus operations, and completion handlers translate `TC_*`, `TF_*`, `TI_*`, and `TU_*` opcodes into `SAS_TASK_COMPLETE`, `SAS_TASK_UNDELIVERED`, or recovery statuses.

## Risks

Layout drift is the largest risk. Any field movement, packing change, or endian mistake can break firmware parsing of SCBs/DDBs or driver parsing of completion entries.

Scatter-gather format is subtle: embedded elements, end-of-list/end-of-segment flags, and linked external SG lists must match firmware expectations. Response-buffer status paths depend on correct empty-buffer indexing.

Completion opcodes encode nuanced delivery semantics. Misclassifying `TF`, `TI`, `TU`, or `TA` statuses can cause upper layers to retry incorrectly, lose abort state, or fail device recovery.

## Test and Build Signals

Build signals include successful compilation of task, TMF, SCB, and sequencer code using these structures and macros. Type errors around packed fields, endian conversions, or libsas structure names indicate header/API drift.

Runtime validation should include SSP reads/writes, SATA/STP commands, SMP management requests, PHY enable/reset, hotplug events, response IU handling, underrun/overrun paths, abort task, LU reset, and clear-nexus recovery. Firmware download and sequencer initialization also indirectly validate DDB and SCB layout assumptions.
