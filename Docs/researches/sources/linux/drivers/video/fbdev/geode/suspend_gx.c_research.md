# Research: sources/linux/drivers/video/fbdev/geode/suspend_gx.c

## Purpose
This file implements suspend/resume register save and restore for the AMD Geode GX fbdev driver. It preserves GP, DC, VP, FP, palette, and key MSR state around powerdown.

## Important APIs/data structures
- `gx_save_regs()` waits for the BLT engine, saves `MSR_GX_MSR_PADSEL` and `MSR_GLCP_DOTPLL`, unlocks the DC, copies GP/DC/VP/FP register blocks, and saves the DC palette.
- `gx_set_dotpll()` restores the dot PLL and waits for lock.
- `gx_restore_gfx_proc()`, `gx_restore_display_ctlr()`, and `gx_restore_video_proc()` restore hardware blocks while skipping unsafe/reserved registers.
- `gx_disable_graphics()` and `gx_enable_graphics()` sequence output shutdown and final re-enable.
- Public `gx_powerdown()` and `gx_powerup()` are called from `gxfb_core.c` PM callbacks.

## Control flow
Powerdown is idempotent: if not already powered down, it saves state, disables video/CRT/panel/display FIFO paths, and sets `powered_down`. Powerup is also idempotent: it restores PLL and register blocks, restores panel state, enables VP/DC configuration registers in a safe order, locks the DC, and clears `powered_down`.

## Dependencies
The code depends on `gxfb.h` register definitions, Linux fbdev state, x86 MSR access, CS5535 MSR identifiers, MMIO accessors, and delay helpers. It assumes `gxfb_core.c` has initialized all mapped register pointers and that the display state in `struct gxfb_par` is valid.

## Integration points
The only public integration points are `gx_powerdown()` and `gx_powerup()`, which are wired into `gxfb_core.c` device PM operations under `console_lock()`. The implementation shares register layout with `video_gx.c` and the mode-setting code.

## Risks
The save/restore loops depend on register counts and reserved-register exclusions from `gxfb.h`; restoring an unsafe register can lock hardware or enable outputs too early. Busy-wait on BLT status can hang on broken hardware. The code copies from `void __iomem` regions with `memcpy`, so portability depends on the architecture and existing driver assumptions.

## Test/build signals
Build linkage proves `gx_powerdown()` and `gx_powerup()` match `gxfb.h`. Runtime signals are successful suspend/resume cycles with unchanged mode, palette, CRT/FP state, and no PM error from `gxfb_resume()`.
