# Research: sources/linux/drivers/video/fbdev/geode/lxfb_ops.c

## Purpose
This file contains the low-level AMD Geode LX hardware operations used by `lxfb_core.c`: dot-clock selection, graphics disable/enable sequencing, framebuffer-size discovery, mode programming, palette programming, blanking, and full register save/restore for power management.

## Important APIs/data structures
- `pll_table[]` maps available dot-clock frequencies to PLL register values.
- `lx_set_dotpll()` programs `MSR_GLCP_DOTPLL` and waits for the lock bit.
- `lx_set_clock()` chooses the nearest PLL entry for `info->var.pixclock`.
- `lx_graphics_disable()` and `lx_graphics_enable()` sequence DC/VP/FP shutdown and re-enable.
- Public helpers `lx_framebuffer_size()`, `lx_set_mode()`, `lx_set_palette_reg()`, `lx_blank_display()`, `lx_powerdown()`, and `lx_powerup()` are consumed by the core driver.
- PM helpers save/restore GP/DC/VP/FP registers, palettes, horizontal/vertical filter coefficients, VP coefficient RAM, and key MSRs in `struct lxfb_par`.

## Control flow
Mode setting unlocks the display controller, disables graphics, programs the nearest dot PLL, configures CRT/panel output format MSRs, resets buffer offsets and scaling/filter defaults, computes pitch and dirty-video RAM boundaries, writes timings from fbdev margins/sync lengths, enables outputs, writes display/general configuration registers, and locks the DC. Blanking maps fbdev blank modes to DAC, sync, CRT, and panel power bits. Powerdown saves all relevant state, disables graphics, and marks `powered_down`; powerup restores PLL, GP, DC, VP, FP, palettes, filter coefficients, and final enable registers.

## Dependencies
The file depends on `lxfb.h`, fbdev structures, delay helpers, CS5535/VSA probing, x86 MSR access, and port I/O for VSA II framebuffer-size reporting. It assumes the core driver has mapped `gp_regs`, `dc_regs`, and `vp_regs`.

## Integration points
`lxfb_core.c` calls this file through direct helper symbols. The code integrates with CS5535 VSA and non-VSA memory reporting, OLPC/output selection through `par->output`, and Linux PM through `lx_powerdown()`/`lx_powerup()` invoked by dev PM callbacks.

## Risks
PLL selection is nearest-table matching, not exact synthesis; unsupported or unusual pixclocks may run at a nearby rate. Several register/MSR bits are marked undocumented. Busy-wait loops on GP status and PLL lock can stall if hardware misbehaves. PM restore intentionally skips reserved and selected control registers; changes must preserve ordering so FIFOs and outputs are enabled last.

## Test/build signals
Good signals are stable display after `lx_set_mode()`, correct palette colors in 8 bpp, correct CRT/panel blank transitions, valid framebuffer-size discovery on VSA and non-VSA systems, and suspend/resume restoring the same mode without corruption.
