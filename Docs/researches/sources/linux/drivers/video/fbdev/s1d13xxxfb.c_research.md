# Research: sources/linux/drivers/video/fbdev/s1d13xxxfb.c

## Purpose
`s1d13xxxfb.c` implements a platform framebuffer driver for Epson S1D13505, S1D13506, and S1D13806 display controllers. It maps platform-provided VRAM and register resources, optionally runs board-specific initialization tables, derives fbdev state from current hardware registers, registers fb operations, supports palette and blanking controls, provides y-panning, and enables S1D13506 bitblt acceleration for copy and solid fill.

## Important APIs/Data Structures
The driver registers `s1d13xxxfb_driver` under `S1D_DEVICENAME`. `s1d13xxxfb_fix` provides fixed fb metadata. Product detection uses `s1d13xxxfb_prod_ids[]` and `s1d13xxxfb_prod_names[]`. `s1d13xxxfb_fbops` provides basic fbdev operations, while `s1d13xxxfb_fbops_s1d13506` adds accelerated `fb_fillrect`, `fb_copyarea`, and software `cfb_imageblit`. The private state is `struct s1d13xxxfb_par` from `<video/s1d13xxxfb.h>`, including mapped registers, product/revision, display flags, pseudo palette, and suspend buffers. A global `s1d13xxxfb_bitblt_lock` serializes bitblt engine use.

## Control Flow
`module_init(s1d13xxxfb_init)` registers the platform driver after honoring non-module fb options. `s1d13xxxfb_probe()` runs optional platform video init, validates two memory resources, requests and maps VRAM/registers, reads product and revision from `S1DREG_REV_CODE`, selects fbops based on product ID, optionally runs platform init register tables, calls `s1d13xxxfb_fetch_hw_state()`, and registers the framebuffer. Runtime fbops call `s1d13xxxfb_set_par()` to update display bpp mode, `s1d13xxxfb_setcolreg()` to program pseudo or true-color palettes, `s1d13xxxfb_blank()` to enable or disable LCD/CRT outputs, and `s1d13xxxfb_pan_display()` to change the display start address. S1D13506 acceleration programs BBLT registers, starts the engine, and polls completion.

## Dependencies
The file depends on Linux platform devices, fbdev, I/O memory mapping, spinlocks, PM hooks, and `<video/s1d13xxxfb.h>` for register offsets, product IDs, platform data, and private state. Platform data can provide `platform_init_video`, `platform_suspend_video`, `platform_resume_video`, `initregs`, and init-register count. The driver expects resource 0 to be framebuffer memory and resource 1 to be registers.

## Integration Points
Board/platform code integrates by creating a platform device with two `IORESOURCE_MEM` resources and optional `s1d13xxxfb_pdata`. The fbdev core integrates through the selected fbops table. Hardware initialization can be delegated to platform init tables using `s1d13xxxfb_runinit()`. PM integration saves register state on suspend, enters power-save mode, restores registers on resume, and re-enables the previously active outputs.

## Risks
The file explicitly notes missing proper `check_var()` and limited mode-change support, so `set_par()` trusts `info->var` more than typical fbdev drivers. Resource error unwinding uses the common remove helper even after partial initialization, so resource-request ordering matters. Bitblt acceleration only supports at least S1D13506 and uses polling with finite timeouts but no detailed error propagation. Suspend saves registers but framebuffer save is disabled, and resume writes back all registers including read-only ones by design. LCD/CRT dual-output is not fully supported; when both are enabled, the driver warns and uses LCD-derived state.

## Test/Build Signals
Build signal is successful compilation with the relevant S1D13xxx fbdev option and platform header definitions. Runtime signals include product/revision logs, successful mapping of regs and framebuffer, `register_framebuffer()` success, correct derived resolution/bpp/line length from hardware registers, working CLUT or pseudo-palette updates, LCD/CRT blank and powerdown behavior, y-panning bounds enforcement, and accelerated copy/fill completing without bitblt timeout on S1D13506.
