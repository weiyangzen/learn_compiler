# Research: sources/linux/drivers/scsi/mesh.h

## Purpose
This header defines the private command state, MMIO register layout, and register bit constants used by the PowerMac MESH SCSI driver. It is the local hardware contract between `mesh.c` and the Macintosh Enhanced SCSI Hardware controller.

## Important APIs/data structures
`struct mesh_cmd_priv` is the per-command private area allocated by the SCSI host template. It stores `this_residual`, the last SCSI message byte, and the SCSI status byte. `mesh_priv()` converts a `struct scsi_cmnd *` to that private area through `scsi_cmd_priv()`.

`struct mesh_regs` models the controller register block as byte registers separated by 15-byte pads, matching the hardware's 16-byte register stride. Important registers include transfer count, FIFO, sequence command, bus status, FIFO count, exception, error, interrupt mask, interrupt status, source/destination IDs, sync parameters, chip ID, and selection timeout.

The macro groups define sequence commands (`SEQ_ARBITRATE`, `SEQ_SELECT`, `SEQ_COMMAND`, `SEQ_DATAIN`, `SEQ_MSGIN`, `SEQ_BUSFREE`, and others), sequence flags (`SEQ_DMA_MODE`, `SEQ_ATN`, `SEQ_ACTIVE_NEG`), SCSI bus signal bits (`BS0_REQ`, `BS0_ACK`, `BS0_MSG`, `BS1_RST`, `BS1_BSY`, `BS1_SEL`), bus phase encodings, exception bits, error bits, interrupt bits, and sync-parameter packing helpers (`SYNC_OFF`, `SYNC_PER`, `SYNC_PARAMS`, `ASYNC_PARAMS`).

## Control flow
The header has no standalone runtime control flow beyond the `mesh_priv()` inline accessor. Its constants are consumed by `mesh.c` when issuing hardware sequences, decoding interrupt causes, selecting the next SCSI phase, setting synchronous transfer parameters, and reporting command results.

## Dependencies
The header assumes the including file has already declared `struct scsi_cmnd` and made `scsi_cmd_priv()` visible. The register layout is meant for use through Linux I/O accessors such as `in_8()` and `out_8()` from the driver implementation. Integer layout is byte-specific and relies on the kernel's fixed-width `unsigned char`/`char` storage for register offsets.

## Integration points
`mesh.c` includes this header directly and uses `struct mesh_regs` as a volatile MMIO view of the ioremapped controller resource. `mesh_template.cmd_size` is set to `sizeof(struct mesh_cmd_priv)`, tying the SCSI midlayer's command allocation to `mesh_priv()`. Bus phase and interrupt constants drive the state transitions in `start_phase()`, `cmd_complete()`, `phase_mismatch()`, `handle_error()`, and `handle_exception()`.

## Risks
The padded register layout is hardware ABI; changing field order, type size, or padding would break MMIO access offsets. The sync parameter macros assume the controller's packed offset/period field format, and `ASYNC_PARAMS` is a hardware-specific magic value. `mesh_priv()` has no validation and is only safe for commands allocated by a host template whose `cmd_size` includes `struct mesh_cmd_priv`.

## Test/build signals
Build validation comes from compiling `mesh.c` with this header and ensuring all register, phase, exception, error, and interrupt constants match the code's switch cases. Runtime validation is indirect: correct command phase progression, interrupt decoding, sync negotiation, and command result reporting indicate that the register definitions and private command layout match the hardware and SCSI host allocation.
