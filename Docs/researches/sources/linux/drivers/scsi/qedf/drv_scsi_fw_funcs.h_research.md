# Research: sources/linux/drivers/scsi/qedf/drv_scsi_fw_funcs.h

## Purpose
`drv_scsi_fw_funcs.h` declares shared QEDF SCSI firmware helper types and APIs. It packages SGL, DIF, and initiator command parameters and exposes helper functions for SGL mode classification and context initialization.

## Important APIs/Data Structures
- `struct scsi_sgl_task_params` describes an SGL pointer, physical address, total byte length, number of SGEs, and whether a small middle SGE exists.
- `struct scsi_dif_task_params` describes data-integrity/protection settings including reference/application tags, DIF block size, network/host placement, guard/protection type, validation/forwarding flags, and connection-error behavior.
- `struct scsi_initiator_cmd_params` carries an extended CDB SGE and sense data buffer physical address for initiator commands.
- `scsi_is_slow_sgl()` classifies SGLs for firmware mode selection.
- `init_scsi_sgl_context()` fills firmware SGL context and cached SGE descriptors from `scsi_sgl_task_params`.

## Control Flow
The header has no executable control flow. It defines the data contract consumed by `drv_scsi_fw_funcs.c` and FCoE task initialization code: higher-level QEDF code builds task parameter structs, then helper implementations encode them into firmware context structures.

## Dependencies
- Includes `<linux/qed/common_hsi.h>`, `<linux/qed/storage_common.h>`, and `<linux/qed/fcoe_common.h>` for QED/FCoE HSI definitions, SGE structures, SGL context structures, regpair addresses, and DIF constants.
- The declared functions are implemented by `drv_scsi_fw_funcs.c` and linked into QEDF through the sibling Makefile.

## Integration Points
- Included by `drv_fcoe_fw_funcs.h` and `drv_fcoe_fw_funcs.c`.
- Serves as a shared interface between QEDF's SCSI/FCoE I/O preparation code and firmware-specific context builders.
- The DIF parameter struct is an integration placeholder for protection-information capable task setup, even though this work item's implementation file only uses SGL helpers.

## Risks
- Many fields map directly to firmware semantics; changing boolean meanings or tag masks can break DIF/protection behavior when used.
- Callers must ensure physical addresses and SGE lists are DMA-mapped and valid for firmware access before invoking the helpers.
- The header depends on QED HSI headers; HSI version changes can require synchronized updates here and in the implementation.

## Test/Build Signals
- Build signals include successful inclusion with QED HSI headers and matching function prototypes.
- Integration tests should exercise QEDF I/O setup paths that pass SGL parameters through this interface, especially fragmented SG lists and any future DIF-enabled commands.
