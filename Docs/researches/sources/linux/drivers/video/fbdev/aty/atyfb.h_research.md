# Research: sources/linux/drivers/video/fbdev/aty/atyfb.h

## Purpose

`atyfb.h` is the shared internal header for the ATI Mach64 framebuffer driver family. It defines common state structures, PLL/DAC operation interfaces, feature flags, register access helpers, wait helpers, and exported acceleration/cursor entry points used by Mach64 source files.

## Important APIs and Data Structures

- `struct crtc` stores Mach64 CRTC register values, virtual geometry, offsets, bpp, acceleration pixel width/chain mask, and optional LCD shadow/stretching fields.
- `struct aty_interrupt` tracks a wait queue, interrupt count, and panning state.
- `struct pll_info`, `PLL_BLOCK_MACH64`, `struct pll_514`, `struct pll_18818`, `struct pll_ct`, and `union aty_pll` represent multiple PLL implementations.
- `struct atyfb_par` is the primary Mach64 private state, including pseudo palette, hardware palette cache, DAC/PLL ops, MMIO base, CRTC/PLL state, feature flags, memory/clock limits, PCI/resource data, interrupt state, write-combining cookie, and saved state.
- `struct aty_dac_ops` and `struct aty_pll_ops` provide pluggable DAC/PLL backend methods.
- `aty_ld_le32()`, `aty_st_le32()`, `aty_st_le16()`, `aty_ld_8()`, and `aty_st_8()` are inline register accessors.

## Control Flow

This header mostly supplies declarations and inline helpers. Register helpers adjust `regindex` for block-1 registers, then use Atari-specific I/O functions under `CONFIG_ATARI` or normal `readl`/`writel`/`readb`/`writeb` otherwise. `wait_for_fifo()` polls `FIFO_STAT` until the requested number of FIFO entries is available and updates cached `fifo_space`. `wait_for_idle()` requests a full FIFO wait, then polls `GUI_STAT` until the accelerator is idle and clears `blitter_may_be_busy`.

## Dependencies

The header includes `<linux/io.h>`, `<linux/spinlock.h>`, and `<linux/wait.h>`, and requires Mach64 register constants such as `FIFO_STAT` and `GUI_STAT` from adjacent driver headers or include order. It declares external DAC, PLL, cursor, and acceleration functions implemented by other Mach64 files.

## Integration Points

- Used by Mach64 `atyfb` sources selected by `aty/Makefile`, including base, acceleration, cursor, and chip-specific files.
- Abstracts hardware differences through `aty_dac_ops`, `aty_pll_ops`, and feature flags such as `M64F_CT`, `M64F_GT`, `M64F_XL_MEM`, and `M64F_LT_LCD_REGS`.
- Provides fbdev drawing entry points `atyfb_copyarea()`, `atyfb_fillrect()`, and `atyfb_imageblit()` for use by the driver ops table.

## Risks

- Inline register helpers silently rewrite indexes `>= 0x400` by subtracting `0x800`; this is a hardware-specific convention that can surprise new callers.
- `wait_for_fifo()` and `wait_for_idle()` are polling loops without explicit timeout in this header, so hardware hangs can stall callers.
- `struct atyfb_par` is broad and shared across many modules; changes can have wide ABI-like impact inside the driver.
- Conditional LCD and architecture fields mean build coverage must include multiple configs to catch layout and reference issues.

## Test and Build Signals

- Build `CONFIG_FB_ATY` with `CONFIG_FB_ATY_GX`, `CONFIG_FB_ATY_CT`, optional generic LCD, Atari, and non-Atari configurations to exercise declarations and conditional fields.
- Runtime signals are stable register access, correct PLL/DAC backend dispatch, hardware cursor/acceleration initialization, successful FIFO/idle waits, and correct fbdev drawing operations.
