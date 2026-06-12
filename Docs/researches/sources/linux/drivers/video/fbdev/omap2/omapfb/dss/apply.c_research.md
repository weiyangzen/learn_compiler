# Research: sources/linux/drivers/video/fbdev/omap2/omapfb/dss/apply.c

## Purpose
This file implements the legacy OMAP DSS compatibility apply engine. It bridges overlay and manager user-facing state to DISPC hardware programming, tracks dirty state across software caches and hardware shadow registers, handles GO-bit synchronization, supports manual-update displays, installs manager/overlay ops, initializes sysfs compatibility, and owns the compatibility init/uninit reference count.

## Important APIs/Data Structures
- `struct ovl_priv_data` tracks per-overlay `user_info`, committed `info`, dirty flags, shadow dirty flags, enabled/enabling state, and FIFO thresholds.
- `struct mgr_priv_data` tracks per-manager `user_info`, committed `info`, dirty/shadow flags, busy/updating/enabled state, timings, LCD config, and optional framedone callback.
- `dss_data` contains fixed arrays for overlay and manager private data plus an IRQ-enabled flag.
- `data_lock` protects `dss_data` in IRQ and normal contexts; `apply_lock` serializes blocking operations.
- `omapdss_compat_init()` and `omapdss_compat_uninit()` are exported entry points for setting up and tearing down the compatibility layer.
- `apply_mgr_ops` installs manager operations such as connect, disconnect, start update, enable, disable, timing config, LCD config, and framedone handler registration.

## Control Flow
Initialization is reference-counted. The first `omapdss_compat_init()` call initializes private state, creates manager/overlay sysfs objects, initializes overlays, patches manager and overlay operation pointers, installs manager ops, initializes display sysfs, and initializes DISPC IRQ handling while the DISPC runtime PM reference is held.

The apply path is staged. User callbacks such as `dss_ovl_set_info()` and `dss_mgr_set_info()` validate simple fields and mark `user_info_dirty`. `omap_dss_mgr_apply()` checks the full manager configuration, promotes dirty user state to committed state, writes registers when allowed, and sets GO bits. The file models four state levels: user info, committed info, DISPC shadow registers, and active hardware registers.

The IRQ handler `dss_apply_irq_handler()` runs on vsync/framedone interrupts. It refreshes `updating` and GO-busy status, clears shadow dirty flags once GO completes, writes any pending register updates, sets new GO bits, completes waiters for extra-info updates, invokes manual framedone callbacks, and unregisters itself when no longer needed.

Manager/overlay enable paths validate configuration, set FIFO thresholds, write registers, set GO bits, and synchronously enable DISPC output for auto-update managers. Disable waits for pending extra-info updates and synchronously disables output before marking the manager disabled.

## Dependencies
- OMAP DSS public types and callbacks from `<video/omapfb_dss.h>`.
- Internal DSS helpers from `dss.h` and feature queries from `dss_features.h`.
- DISPC register programming APIs and IRQ helpers through `dispc-compat.h` and other internal DISPC declarations.
- Kernel spinlocks, mutexes, completions, jiffies, and module/export APIs.

## Integration Points
- Supplies the manager and overlay callback implementations consumed by fbdev-style OMAP DSS users.
- Calls `dispc_ovl_setup()`, `dispc_mgr_setup()`, `dispc_mgr_set_timings()`, `dispc_mgr_set_lcd_config()`, and synchronous DISPC manager enable/disable helpers.
- Registers a shared vsync/framedone ISR through `omap_dispc_register_isr()`.
- Initializes `display-sysfs.c`, manager sysfs, and overlay sysfs as part of compatibility setup.

## Risks
- The code is lock-sensitive: some paths call register-writing helpers while holding `data_lock`, and only nonblocking-safe operations should be reachable there.
- Dirty state handling is complex; missed dirty or shadow transitions can leave software state ahead of hardware.
- Manual-update displays have special cases where disabling an overlay may require an additional manager update before reassignment is safe.
- Error handling inside IRQ-time register writes is limited; `dss_ovl_write_regs()` disables the overlay on setup failure but cannot fully recover FIFO tuning.
- There are duplicated local declarations in the source (`struct mgr_priv_data *mp;` repeated in two functions), which is a build signal to watch closely depending on compiler rules and exact source state.

## Test and Build Signals
- Build coverage requires compiling the OMAP DSS composite object because this file is unconditionally included when `FB_OMAP2_DSS` is built.
- Runtime validation should cover compatibility init/uninit reference counting, overlay attach/detach, manager output attach/detach, overlay enable/disable, manager enable/disable, auto-update GO completion, manual-update framedone callbacks, and sysfs-driven apply flows.
- Stress tests should change overlay info during active scanout, wait for GO on overlays/managers, and exercise suspend/removal paths that call `omapdss_compat_uninit()`.
