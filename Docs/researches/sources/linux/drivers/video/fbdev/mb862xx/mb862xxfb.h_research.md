# Research: sources/linux/drivers/video/fbdev/mb862xx/mb862xxfb.h

## Purpose

`mb862xxfb.h` is the shared private/public interface for the Fujitsu MB862xx framebuffer driver. It defines userspace ioctls, controller type identifiers, mode configuration data, private driver state, register access macros, and optional feature hooks.

## Important APIs/Data Structures

`struct mb862xx_l1_cfg` describes layer-1 capture/display scaling geometry and mirroring for ioctls. `struct mb862xx_gc_mode` carries board default mode, bpp, VRAM size, clock, and memory-mode values. `struct mb862xxfb_par` is the central private state containing mapped framebuffer/MMIO bases, relocated register blocks, IRQ, controller type, I2C adapter, capture buffers, layer configuration, and pseudo-palette.

## Control Flow

The header has no runtime flow, but compile-time flow selects real or inline no-op I2C hooks based on `CONFIG_FB_MB862XX_I2C` and rejects incompatible Lime plus PCI GDC configurations. It also selects raw versus normal MMIO accessors depending on `CONFIG_FB_MB862XX_LIME`.

## Dependencies

Kernel-side declarations depend on fbdev types, PCI IDs, resource types, I2C adapter declarations, and configuration symbols. Userspace-visible ioctls depend on ioctl encoding macros.

## Integration Points

`mb862xxfbdrv.c`, `mb862xxfb_accel.c`, and `mb862xx-i2c.c` all share this header. Userspace integrates through `MB862XX_L1_GET_CFG`, `MB862XX_L1_SET_CFG`, `MB862XX_L1_ENABLE`, and `MB862XX_L1_CAP_CTL`.

## Risks

The `inreg()` and `outreg()` macros assume a local variable named `par`, which makes call sites concise but fragile. The header exposes ioctl structures whose layout must remain stable. A single static I2C adapter implementation may not suit multiple device instances.

## Test/Build Signals

Build signals include successful compilation for Lime-only, PCI-only, I2C-enabled, and acceleration-enabled configurations. Runtime signals include valid register base setup in `mb862xxfb_par`, functioning layer ioctls, and correct no-op behavior when optional I2C is disabled.
