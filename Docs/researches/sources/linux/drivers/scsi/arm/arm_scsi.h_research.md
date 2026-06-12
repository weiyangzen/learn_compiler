# Research: sources/linux/drivers/scsi/arm/arm_scsi.h

## Purpose
Provides common scatter-gather cursor helpers for the older ARM SCSI drivers, adapting Linux `struct scsi_cmnd` data buffers into a mutable `struct scsi_pointer` stored in command-private memory.

## Important APIs/Data Structures
`struct arm_cmd_priv` contains one `struct scsi_pointer`. `arm_scsi_pointer()` retrieves that private cursor via `scsi_cmd_priv()`. `copy_SCp_to_sg()` copies the current cursor and remaining scatterlist entries into a contiguous local SG array for ISA/IOMD DMA setup. `next_SCp()` advances to the next scatterlist entry. `get_next_SCp_byte()` and `put_next_SCp_byte()` implement byte-at-a-time PIO movement. `init_SCp()` initializes the cursor from `scsi_sglist()`, `scsi_sg_count()`, `scsi_bufflen()`, and `sg_virt()`.

## Control Flow
Drivers call `init_SCp()` when queueing a command. Data-transfer paths consume or refill the current `SCp->ptr` and decrement `this_residual`, using `next_SCp()` when an SG segment is exhausted. DMA drivers call `copy_SCp_to_sg()` to build an SG list starting at the current partially consumed buffer. With `BELT_AND_BRACES`, `init_SCp()` recomputes total SG length and clamps `phase` if the mid-layer buffer length disagrees with the SG list.

## Dependencies
Depends on Linux scatterlist APIs, SCSI command helpers, `scsi_cmd_priv()`, `scsi_sglist()`, `scsi_sg_count()`, `scsi_bufflen()`, `scsi_for_each_sg()`, and standard memory helpers. It is included by AcornSCSI and the FAS216 board drivers that need `copy_SCp_to_sg()`.

## Integration Points
This file forms the data-buffer contract between the SCSI mid-layer and legacy ARM controller code. `fas216_cmd_priv` deliberately places a `struct scsi_pointer` first so `arm_scsi_pointer()` also works for FAS216 commands. `copy_SCp_to_sg()` integrates with board-specific DMA setup in `cumana_2.c`, `eesox.c`, and `powertec.c`.

## Risks
`copy_SCp_to_sg()` contains a `BUG_ON(bufs + 1 > max)`, so insufficient local SG storage is fatal. `sg_virt()` assumes CPU-accessible mapped SG entries. `init_SCp()` applies a naive clamp when `scsi_bufflen()` disagrees with real SG length, which avoids overruns but may hide upstream request issues. Byte helpers do not check residual before dereferencing.

## Test/Build Signals
Build signals are successful compilation of drivers whose `.cmd_size` matches either `struct arm_cmd_priv` or a compatible first-member layout. Runtime tests should exercise zero-length commands, multi-entry SG lists, partial SG consumption followed by DMA setup, and mismatched buffer lengths to confirm warning and clamp behavior.
