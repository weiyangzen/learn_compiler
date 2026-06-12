# Research: sources/linux/drivers/scsi/ibmvscsi_tgt/libsrp.c

## Purpose

This file provides local SRP helper routines for the IBM virtual SCSI target module. It allocates and recycles SRP IU buffers, manages a simple ring-backed IU pool, parses SRP data descriptors, calculates data lengths, and drives direct or indirect data movement through a caller-supplied RDMA callback.

## Important APIs and Data Structures

- `srp_target_alloc()` initializes an `srp_target` with DMA-coherent receive buffers and an IU free queue.
- `srp_target_free()` releases the DMA ring and IU pool.
- `srp_iu_get()` and `srp_iu_put()` allocate and recycle `struct iu_entry` objects through a locked `kfifo`.
- `srp_transfer_data()` inspects SRP descriptor format and calls either `srp_direct_data()` or `srp_indirect_data()`.
- `srp_data_length()` returns the transfer length encoded in a direct or indirect descriptor.
- `srp_get_desc_table()` determines data direction and descriptor-reported data length for command submission.
- Internal helpers include `srp_ring_alloc()`, `srp_ring_free()`, `srp_iu_pool_alloc()`, `data_out_desc_size()`, and descriptor transfer helpers.

## Control Flow

Allocation starts with `srp_target_alloc()`, which initializes target locking, allocates an array of DMA-coherent `struct srp_buf` entries with `srp_ring_alloc()`, then builds an IU object pool with `srp_iu_pool_alloc()`. The pool stores pointers in a `kfifo` so callers can quickly get and return IU entries.

When the target driver receives a CRQ, it obtains an IU entry with `srp_iu_get()` and copies the remote IU into the entry's DMA buffer. Later, command data transfer calls `srp_transfer_data()`. The function calculates the additional-CDB-aligned descriptor offset, chooses direction with `srp_cmd_direction()`, adjusts the offset for read descriptors when write descriptors precede them, and dispatches based on direct, indirect, or no-data format.

Direct descriptor handling optionally maps the target-core scatterlist, clamps transfer length to the smaller of command data length and descriptor length, calls the supplied RDMA callback, and unmaps. Indirect handling either uses inline descriptor lists or fetches an external indirect table through the RDMA callback before mapping data and moving it. Descriptor-length helpers mirror this parsing for command setup and validation.

## Dependencies

The file depends on Linux allocation, DMA mapping, scatterlist, kfifo, and module infrastructure. It includes `<scsi/srp.h>`, target-core base definitions, `libsrp.h`, and `ibmvscsi_tgt.h`. It is linked into the `ibmvscsis` module rather than built as a separate reusable module in this directory.

## Integration Points

- `ibmvscsi_tgt.c` uses the IU pool functions during probe, CRQ receive, command allocation, and resource cleanup.
- Data transfer is abstracted through `srp_rdma_t`, allowing the target driver to provide `ibmvscsis_rdma()` as the transport-specific implementation.
- The helper understands SRP direct and indirect descriptor layouts from the SCSI RDMA Protocol and target-core scatterlist layout from `struct se_cmd`.

## Risks

- External indirect descriptor handling depends on copying the descriptor table from client memory before using it. RDMA or allocation failures must be propagated or the target may transfer against invalid descriptors.
- `srp_direct_data()` returns `0` when `dma_map_sg()` returns zero, while other failures use negative errors; callers must treat nonzero/zero consistently.
- Descriptor offsets depend on `add_cdb_len & ~3` and `data_out_desc_size()`. Incorrect assumptions about SRP additional CDB encoding can parse the wrong buffer area.
- The helper maps data with `DMA_BIDIRECTIONAL` regardless of command direction, which is conservative but may hide direction-specific mistakes.

## Test and Build Signals

- Build coverage comes through the `ibmvscsis` composite module.
- Runtime validation should cover no-data commands, direct descriptors, inline indirect descriptors, external indirect descriptors, READ and WRITE directions, and scatterlists with multiple segments.
- Useful failure-path tests include exhausted IU pool, DMA allocation failure for rings or external descriptor tables, invalid descriptor formats, and RDMA callback failures.
