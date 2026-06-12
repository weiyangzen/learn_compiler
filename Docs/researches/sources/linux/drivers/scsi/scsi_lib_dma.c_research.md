# Research: sources/linux/drivers/scsi/scsi_lib_dma.c

## Purpose

`scsi_lib_dma.c` contains the SCSI library helpers that depend directly on the DMA mapping API. It maps and unmaps a SCSI command's data scatter-gather list against the host DMA device.

The file is intentionally small so DMA-dependent code is isolated from the rest of the SCSI queueing library.

## Important APIs and Data Structures

- `scsi_dma_map(struct scsi_cmnd *cmd)` maps the command data SG list and returns the number of mapped segments, zero for no SG data, or `-ENOMEM` on mapping failure.
- `scsi_dma_unmap(struct scsi_cmnd *cmd)` unmaps a command data SG list if one is present.

The important data structures are `struct scsi_cmnd`, `struct scsi_device`, `struct Scsi_Host`, and the command's `struct scatterlist` table accessed through `scsi_sg_count()` and `scsi_sglist()`.

## Control Flow

`scsi_dma_map()` checks whether the command has data SG entries. If not, it returns zero. If data exists, it obtains the DMA device from `cmd->device->host->dma_dev`, calls `dma_map_sg()` with the command's data direction, and treats a zero mapped segment count as allocation or mapping failure by returning `-ENOMEM`.

`scsi_dma_unmap()` mirrors that logic. If the command has SG entries, it uses the same host DMA device and command data direction to call `dma_unmap_sg()`.

## Dependencies

This file depends on the kernel DMA mapping API, SCSI command helper accessors, host DMA-device initialization, and correct scatter-gather setup by `scsi_alloc_sgtables()` in `scsi_lib.c`.

It includes SCSI command, device, and host headers plus block and device headers for request and DMA-facing types.

## Integration Points

- Low-level SCSI drivers commonly call `scsi_dma_map()` before programming hardware DMA and `scsi_dma_unmap()` after completion.
- Host setup in other files is responsible for setting `shost->dma_dev`.
- Scatter-gather tables are allocated and populated by `scsi_lib.c` before these helpers are useful.
- `hosts.c` and error or abort completion helpers may call unmap paths when force-completing commands.

## Risks

- The map and unmap calls must use the same SG list, segment count, DMA device, and data direction. Changing any of those between map and unmap can corrupt DMA API accounting.
- `dma_map_sg()` can return fewer mapped segments than input SG entries; callers must use the return value when programming hardware.
- A command without SG entries returns zero, which is not an error. Callers must distinguish zero-data commands from negative errors.
- These helpers do not map protection SG lists; integrity metadata uses separate paths.

## Test/Build Signals

- Build coverage requires DMA API availability and SCSI command accessor definitions.
- Driver tests should verify map/unmap pairing for read, write, and no-data commands.
- Fault injection around `dma_map_sg()` returning zero should verify callers handle `-ENOMEM` without attempting DMA.
- DMA-debug runtime checks are the most useful validation for mismatched map/unmap parameters.
