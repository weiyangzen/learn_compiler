# Research: sources/linux/drivers/dma/dw-edma/dw-hdma-v0-debugfs.c

## Purpose
- Implements debugfs register exposure for the native HDMA v0 backend.
- Provides a straightforward per-direction, per-channel view of HDMA channel state for debugging and bring-up.

## Important APIs/Data Structures
- `struct dw_hdma_debugfs_entry` stores a register name and MMIO address for a debugfs file.
- Main helpers are `dw_hdma_debugfs_u32_get()`, `dw_hdma_debugfs_create_x32()`, `dw_hdma_debugfs_regs_ch()`, `dw_hdma_debugfs_regs_wr()`, `dw_hdma_debugfs_regs_rd()`, and `dw_hdma_debugfs_regs()`.
- `dw_hdma_v0_debugfs_on()` is the exported backend hook that creates the debugfs subtree.

## Control Flow
- When called by the backend, `dw_hdma_v0_debugfs_on()` verifies debugfs availability, publishes map-format and channel-count metadata, and creates a `registers/` directory tree.
- The write and read register builders create one subdirectory per channel and fill it with readable register files for control, address, interrupt, and MSI state.
- Each debugfs read executes `dw_hdma_debugfs_u32_get()`, which performs a single 32-bit MMIO read from the stored register address.

## Dependencies
- Depends on `debugfs`, HDMA v0 register definitions, and the common eDMA state that supplies `dbg_dev_root`.
- Unlike the eDMA legacy backend, it does not need viewport synchronization because the register map is directly per-channel.

## Integration Points
- Invoked by `dw_hdma_v0_core_debugfs_on()` from the HDMA backend ops table.
- Mirrors the same register blocks programmed by `dw-hdma-v0-core.c`, making it useful for correlating runtime hardware state with transfer behavior.

## Risks
- Debugfs entries are read-only but still require stable device lifetime; misuse after removal would be unsafe if ownership assumptions changed.
- Register coverage is manual, so newly added HDMA registers will not appear automatically.

## Test/Build Signals
- Build success under `CONFIG_DEBUG_FS` is the immediate signal.
- Runtime verification is the presence of direction/channel register directories and readable MMIO state under the DMA debugfs node.
