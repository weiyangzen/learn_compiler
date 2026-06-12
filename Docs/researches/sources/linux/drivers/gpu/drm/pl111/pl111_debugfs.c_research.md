# Research: sources/linux/drivers/gpu/drm/pl111/pl111_debugfs.c

## Purpose

`pl111_debugfs.c` adds a PL111 debugfs register dump. It exposes a `regs` file that prints selected CLCD register names, offsets, and current values for debugging display controller state.

## Important APIs/Data Structures

- `pl111_reg_defs[]`: static table mapping CLCD register offsets to names using the `REGDEF()` macro.
- `pl111_debugfs_regs()`: debugfs show callback that obtains `struct drm_device` from `drm_info_node`, then reads each register from `priv->regs`.
- `pl111_debugfs_list[]`: DRM debugfs file list containing `"regs"`.
- `pl111_debugfs_init()`: public initializer that registers the file list under the DRM minor debugfs root.

## Control Flow

When debugfs support is built, driver setup calls `pl111_debugfs_init()`. DRM creates the `regs` debugfs file. Reading the file iterates through `pl111_reg_defs[]`, performs `readl(priv->regs + offset)`, and formats each line with name, offset, and value.

## Dependencies

The file depends on DRM debugfs helpers, `seq_file`, `drm_file`, the PL111 private device structure, and register definitions from `pl111_drm.h`. It is only compiled when `CONFIG_DEBUG_FS` is enabled by the local Makefile.

## Integration Points

It integrates with PL111 DRM minor debugfs setup and uses `dev->dev_private` to access `struct pl111_drm_dev_private`. The register list matches PL111 register offsets from `pl111_drm.h`.

## Risks

The dump assumes `priv->regs` remains mapped while debugfs reads are possible. Register offsets are PL111-oriented; PL110 variants may have different meanings for some control/IRQ registers. Debugfs reads are diagnostic and not synchronized with concurrent display programming, so values may be transient.

## Test/Build Signals

Build signals include `CONFIG_DEBUG_FS=y` compiling `pl111_debugfs.o` and `CONFIG_DEBUG_FS=n` omitting it without unresolved references. Runtime signals include a readable `regs` file under the device debugfs node and plausible values changing when modes are enabled or vblank IRQs fire.
