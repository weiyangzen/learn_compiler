# Research: sources/linux/drivers/video/fbdev/aty/radeon_pm.c

## Purpose

`radeon_pm.c` implements power management for the Radeon framebuffer driver. It handles dynamic clock enable/disable, suspend register save/restore, low-power D2 entry, D3-cold resume workarounds for selected laptops and PowerMac models, SDRAM/memory-controller reinitialization, PCI PM callbacks, and PM initialization/exit policy.

## Important APIs and Data Structures

- Public API: `const struct dev_pm_ops radeonfb_pci_pm_ops`, `radeonfb_pm_init()`, and `radeonfb_pm_exit()`.
- `enum radeon_pm_mode` in `radeonfb.h` tracks supported PM capability bits: none, D2 sleep, and off/D3-cold recovery.
- `rinfo->save_regs[100]` stores PLL, display, GPIO, memory controller, palette, TMDS/LVDS, AGP, and other state across suspend.
- `reinit_function_ptr rinfo->reinit_func` points to chip/platform-specific cold-resume paths such as `radeon_reinitialize_M10()` or PPC M9+ paths.
- x86 workaround table maps subsystem IDs to `pm_mode` modifiers and optional reinit functions.
- Internal register helpers `OUTMC()` and `INMC()` access memory-controller indirect registers.

## Control Flow

Dynamic clock control is separate from system suspend. `radeon_pm_enable_dynamic_mode()` and `radeon_pm_disable_dynamic_mode()` program PLL force/dynamic bits differently for R100, RV100, RV350/M10, R300/R350, IGP, mobility, and other chip families. `radeonfb_pm_init()` selects the requested dynclk behavior, disables dynclk on RS480, applies PowerMac PM capability detection, applies x86 workaround table unless ignored, and honors forced D2 sleep.

Suspend enters through `radeonfb_pci_suspend_late()` via `dev_pm_ops`. Freeze/prethaw events are mostly no-ops. For real suspend/hibernate it locks the console, marks fbdev suspended, idles/resets acceleration, blanks the screen, sets `asleep` and `lock_blank`, stops the LVDS timer, invokes PowerMac AGP suspend hooks when built, saves registers for D3-cold-capable paths, optionally powers down LVDS, and enters D2 through `radeon_set_suspend()` when supported.

`radeon_set_suspend()` disables dynamic clocks, saves registers, prepares mobility chips for suspend by programming V2CLK, disabling I/O pads, setting low current, programming PM registers, resetting MDLL for older chips, disables/saves PCI state, and repeatedly writes PCI PM state through `radeonfb_whack_power_state()`. Resume from D2 restores registers and resets SDRAM in chip-family-specific order.

Resume enters `radeonfb_pci_resume()`. It locks the console, detects power loss by comparing saved clock registers, invokes a cold reinit function if needed, or resumes from D2. It then restores the saved video mode with register-only mode write, reinitializes acceleration, restores pan/cmap, un-suspends fbdev, unblanks, resumes PowerMac AGP, and reapplies dynamic clock policy.

Large helper sections implement memory-controller and PLL reinitialization for M10/RV350, M9+/RV280 PowerMac, older mobility chips, and RV200-style SDRAM reset sequences.

## Dependencies

This file depends on `radeonfb.h`, `<video/radeon.h>` constants through the header, PCI PM state APIs, fbdev suspend and console locking, AGP backend hooks, optional PowerMac platform feature APIs, and `ati_ids.h` for subsystem workaround IDs. It calls base/acceleration functions `radeon_screen_blank()`, `radeon_write_mode()`, `radeon_engine_idle()`, `radeonfb_engine_reset()`, and `radeonfb_engine_init()`.

## Integration Points

- `radeon_base.c` binds `radeonfb_pci_pm_ops` into the PCI driver and calls `radeonfb_pm_init()` after initial state save.
- The PM code uses `rinfo->state` and `init_state` established by base mode setup and restores display state through base register writers.
- Acceleration integration is explicit: engines are idled/reset before suspend and reinitialized after resume.
- fbdev core integration uses `fb_set_suspend()`, `fb_pan_display()`, `fb_set_cmap()`, and console locking.
- Platform integration includes PCI power state transitions, PowerMac AGP suspend/resume, PowerMac wake capability registration, and x86 subsystem-specific workarounds.

## Risks

- The file contains many hard-coded register sequences and timing delays. Small ordering changes can break resume on specific laptop/PowerMac models.
- `save_regs` is an indexed array with implicit meanings; adding/removing saved state is error-prone and lacks type safety.
- Cold-resume support is limited to known models. If power is lost and no `reinit_func` exists, resume reports failure and may require soft boot.
- Dynamic clock paths differ widely by family and revision; enabling dynclk on unsupported chips can cause hangs, which is why RS480 is disabled.
- Suspend manipulates PCI power state, display state, LVDS state, memory controller, and AGP hooks under console lock; deadlock or sleep-context mistakes are possible.
- Several comments document uncertainty or copied firmware traces, indicating fragile hardware knowledge.

## Test and Build Signals

- Build coverage should include `CONFIG_PM`, `CONFIG_X86`, `CONFIG_PPC`, and `CONFIG_PPC_PMAC` combinations because major code paths are conditional.
- Runtime logs identify dynclk enable/disable, workaround detection, suspend/resume events, D2 transitions, and cold-resume failures.
- Functional signals include clean suspend/resume with framebuffer content restored, no fbcon drawing while suspended, acceleration usable after resume, LVDS backlight/display restored, and dynamic clock policy reapplied.
- Hardware validation requires targeted old Radeon families: R100/RV100/RV200/RV250/RV280/RV350/R300/R350/RS480, mobility LVDS systems, ThinkPad/Samsung/Acer x86 workaround systems, and PowerMac Jasper/Snowy/Via systems.
