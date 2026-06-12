# Research: sources/linux/drivers/vfio/pci/pds/cmds.c

## Purpose
This file is the PDS VFIO firmware command layer. It registers the VFIO driver as a PDS client, wraps live-migration requests into PF admin-queue client commands, maps migration-file pages for DMA, and issues dirty-page tracking commands.

## Important APIs/Data Structures
- Public command APIs include client register/unregister, suspend/resume, migration state size/save/restore, host VF LM status, dirty status/enable/disable, and seq/ack dirty bitmap transfer.
- `pds_vfio_client_adminq_cmd()` wraps a `union pds_core_adminq_cmd` inside `PDS_AQ_CMD_CLIENT_CMD` using `pds_vfio->client_id`.
- DMA helpers build `struct pds_lm_sg_elem` arrays from `sg_table` mappings in `struct pds_vfio_lm_file`.

## Control Flow
Probe calls client registration to get a client id from the PF. Suspend first sends `PDS_LM_CMD_SUSPEND`, then polls `PDS_LM_CMD_SUSPEND_STATUS` until completion or timeout. Save/restore map the active migration file's scatterlist through the physical function device, send `PDS_LM_CMD_SAVE` or `PDS_LM_CMD_RESTORE`, then unmap. Dirty logging status checks firmware support for `PDS_LM_DIRTY_BMP_TYPE_SEQ_ACK`; enable/disable control tracking regions; read-seq/write-ack commands transfer bitmap windows through an SGL.

## Dependencies
The layer depends on PDS core interfaces (`pdsc_get_pf_struct()`, `pdsc_adminq_post()`, `pds_client_register()`), PDS admin queue command layouts, Linux DMA mapping APIs, and PDS/VFIO device helpers from local headers.

## Integration Points
`pci_drv.c` uses client register/unregister during probe/remove. `lm.c` uses state-size/save/restore and suspend/resume commands during VFIO migration transitions. `dirty.c` uses status/enable/disable/seq-ack for VFIO log ops.

## Risks
Firmware command completion and DMA direction must match each command. Suspend polling has a fixed timeout and returns `-ETIMEDOUT` on stalled firmware. Client id lifetime is shared across all commands. Dirty disable checks `num_regions` in the completion and treats nonzero as an error.

## Test/Build Signals
Build signals are availability of PDS admin queue definitions. Runtime signals include successful client registration, suspend/resume completion within five seconds, valid migration state sizes, successful DMA mapping/unmapping, and dirty status reporting seq/ack support.
