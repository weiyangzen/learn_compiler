# Research: sources/linux/include/scsi/scsi_cmnd.h

## Purpose
`scsi_cmnd.h` defines the SCSI command object used by the block/SCSI midlayer and low-level drivers. It also provides scatterlist, DMA, residual, protection-information, result-byte, and request-conversion helpers.

## Important APIs/Data Structures
- `MAX_COMMAND_SIZE` defines the default fixed CDB size supported without explicit variable-length handling.
- `struct scsi_data_buffer` wraps an `sg_table` plus byte length.
- `struct scsi_pointer` preserves legacy per-command low-level state.
- `struct scsi_cmnd` stores device linkage, EH work/list state, retry limits, CDB, data buffers, protection metadata, residual/sense fields, flags, state, driver scribble space, and final result.
- Inline helpers expose request conversion, driver-private command data, scatterlist access, residual access, LBA/sector/length calculation, protection metadata, result-byte setters/getters, and transfer length including PI.
- Exported functions include `scsi_done()`, `scsi_finish_command()`, DMA map/unmap, sg table allocation/free, sense building, and internal request allocation.

## Control Flow
The block layer embeds `struct scsi_cmnd` in a request. The midlayer prepares CDB, data buffers, protection settings, sense buffer, and flags, then calls the host template queuecommand. The low-level driver may use fields below the documented boundary and must call `scsi_done()` when finished. Completion and EH paths inspect `result`, residual length, sense data, and flags.

## Dependencies
This header depends on block-mq, DMA mapping, scatterlists, T10 PI, timers, lists, and `scsi_device.h`. Protection helpers depend on block integrity metadata.

## Integration Points
It is the central command contract between upper-level SCSI drivers, the SCSI midlayer, low-level host drivers, libiscsi, libsas, FC/SRP transports, and SG passthrough.

## Risks
The struct comments mark which fields low-level drivers may modify; violating that boundary can corrupt midlayer state. DMA map/unmap must match data buffer lifetime. Protection flags and lengths must be coherent or integrity metadata transfer can be wrong. Completion must occur exactly once.

## Test/Build Signals
Build signals are universal across SCSI drivers. Runtime signals include correct queuecommand/completion behavior, scatterlist mapping, residual reporting, sense generation, DIF/DIX metadata handling, and EH command preparation/restoration.
