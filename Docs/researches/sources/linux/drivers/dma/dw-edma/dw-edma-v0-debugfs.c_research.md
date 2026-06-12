# Research: sources/linux/drivers/dma/dw-edma/dw-edma-v0-debugfs.c

## Purpose
- Exposes a debugfs register view for the DesignWare eDMA v0 backend, covering global registers and per-channel write/read register blocks.
- Gives developers live visibility into eDMA hardware state without modifying the main data path.

## Important APIs/Data Structures
- `struct dw_edma_debugfs_entry` pairs a register name, MMIO address, direction, and channel for debugfs file creation.
- Core helpers are `dw_edma_debugfs_u32_get()`, `dw_edma_debugfs_create_x32()`, `dw_edma_debugfs_regs_ch()`, `dw_edma_debugfs_regs_wr()`, `dw_edma_debugfs_regs_rd()`, and `dw_edma_debugfs_regs()`.
- `dw_edma_v0_debugfs_on()` is the exported entry that populates top-level mode/channel-count files and the register tree.

## Control Flow
- When the backend enables debugfs, `dw_edma_v0_debugfs_on()` checks `debugfs_initialized()`, creates simple metadata files, and then builds a directory tree rooted at `registers/`.
- The write and read directory builders create direction-specific global register entries and channel subdirectories, then populate each with per-channel context registers.
- Reads from debugfs files call `dw_edma_debugfs_u32_get()`, which handles legacy viewport register selection under the raw spinlock before issuing the actual MMIO read.

## Dependencies
- Depends on `debugfs`, v0 register definitions, the common eDMA structures, and legacy-mode raw-spinlock coordination.
- Assumes `dw->dma.dbg_dev_root` has already been created by the DMA Engine debug infrastructure.

## Integration Points
- Wired in via `dw_edma_v0_core_debugfs_on()` from the backend ops table.
- Complements the backend register logic in `dw-edma-v0-core.c` by exposing the same address spaces for inspection.

## Risks
- Debugfs is read-only here, but legacy viewport reads still mutate the shared viewport selector; debug access therefore participates in the same synchronization concerns as normal register access.
- Register lists are hand-maintained, so backend register-map extensions can become invisible if this file is not updated.
- `debugfs_create_file_unsafe()` is appropriate for internal debug instrumentation but inherits the usual lifetime sensitivity of debugfs entries.

## Test/Build Signals
- Build success under `CONFIG_DEBUG_FS` is the immediate signal.
- Runtime validation is the presence of `mf`, `wr_ch_cnt`, `rd_ch_cnt`, and the nested register directories under the DMA debugfs node.
- Useful regression checks include reading legacy-mode channel registers concurrently and verifying unroll/compat-only entries appear for the correct map formats.
