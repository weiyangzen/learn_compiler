# Research: sources/linux/drivers/scsi/qedi/qedi_fw_scsi.h

## Purpose

`qedi_fw_scsi.h` defines the SCSI-side parameter structures used when creating firmware task contexts for qedi iSCSI offload operations.

## Important APIs/Data Structures

- `struct scsi_sgl_task_params` describes an SGL: virtual SGE array, physical SGL address, total buffer size, number of SGEs, and a `small_mid_sge` slow-path hint.
- `struct scsi_dif_task_params` describes data integrity field behavior, including reference tags, application tags, DIF placement, guard type, protection type, validation flags, forwarding flags, and CRC seed behavior.
- `struct scsi_initiator_cmd_params` carries extended CDB SGE information and the physical sense data buffer address.

## Control Flow

There is no executable flow. `qedi_fw.c` populates these structures from SCSI commands and DMA mappings; `qedi_fw_api.c` consumes them when programming firmware contexts.

## Dependencies

The header depends on kernel integer and byte-order types, `qedi_hsi.h`, and QED register-pair/SCSI SGE types. It also includes QED interface definitions.

## Integration Points

- `qedi_fw_iscsi.h` includes this header and exposes these structs in its task-initializer APIs.
- `qedi_map_scsi_sg()` and related send paths in `qedi_fw.c` fill `struct scsi_sgl_task_params`.
- `init_scsi_sgl_context()` and DIF helpers in `qedi_fw_api.c` translate these structs into firmware context fields.

## Risks

- Incorrect `num_sges` or `total_buffer_size` values can corrupt firmware DMA behavior.
- The DIF parameter structure is broad, but qedi callers in the listed files pass `NULL` for DIF in the normal I/O path; future DIF enablement must populate every relevant flag carefully.
- `small_mid_sge` controls slow SGL handling and must reflect page alignment constraints from the mapper.

## Test/Build Signals

- Build success validates the HSI type dependencies.
- Runtime validation comes from successful read/write I/O with single, fast, and slow SGL layouts.
- DIF-related fields are compile-covered by `qedi_fw_api.c`, but the listed send path does not show active DIF runtime coverage.
