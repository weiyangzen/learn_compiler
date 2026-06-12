# Research: sources/linux/drivers/gpu/drm/xe/xe_pm.c

## Purpose
`xe_pm.c` implements Xe system suspend/resume, runtime PM suspend/resume, D3cold policy, PM notifier behavior, runtime-PM reference helpers, and lockdep annotations around PM callback deadlock risks.

## Important APIs/Data Structures
- `xe_pm_suspend()` and `xe_pm_resume()` sequence system sleep transitions.
- `xe_pm_runtime_suspend()` and `xe_pm_runtime_resume()` sequence PCI runtime D3hot/D3cold transitions.
- `xe_pm_init_early()`, `xe_pm_init()`, and `xe_pm_fini()` initialize and tear down PM state.
- Runtime PM helpers include `xe_pm_runtime_get()`, `xe_pm_runtime_put()`, `xe_pm_runtime_get_ioctl()`, `xe_pm_runtime_get_noresume()`, `xe_pm_runtime_get_if_active()`, `xe_pm_runtime_get_if_in_use()`, and `xe_pm_runtime_resume_and_get()`.
- D3cold policy is managed by `xe_pm_set_vram_threshold()` and `xe_pm_d3cold_allowed_toggle()`.
- `xe_pm_block_on_suspend()` and `xe_pm_might_block_on_suspend()` coordinate user/freezable tasks with suspend preparation.

## Control Flow
System suspend blocks suspend-sensitive work, suspends PXP, waits for late-binding work, prepares GTs, suspends display, evicts BOs, suspends GTs, disables IRQs, runs late display suspend, and suspends I2C. Resume reverses critical hardware setup: disables GT C6, reapplies tile workarounds, waits for PCODE, resumes display early, restores pinned BOs, resumes I2C and IRQs, resumes GTs, resumes display, restores late BOs, resumes PXP, restores VF CCS state, and reloads late-bound firmware. Runtime suspend marks the PM callback task, applies lockdep annotations, suspends PXP, releases VRAM userfault mmap offsets, optionally evicts all BOs for D3cold, runtime/system-suspends GTs, disables IRQ/display/I2C, and clears callback state. Runtime resume performs the corresponding D3cold-aware restore. The PM notifier evicts user BOs and prepares pinned BOs before suspend, then unprepares and wakes rebind workers afterward.

## Dependencies
This file depends on Linux runtime PM, suspend notifiers, DMI, lockdep, DRM managed resources, TTM resource managers, display PM, BO eviction/restore, GT idle/suspend/resume, IRQ, I2C, PCODE, PXP, late binding, SR-IOV VF CCS, VM rebind, tracepoints, and workarounds.

## Integration Points
- `xe_pci.c` calls these helpers from PCI system/runtime PM callbacks.
- IOCTL, sysfs, debugfs, execution, memory, and dma-buf paths use runtime PM get/put guards.
- BO and VM subsystems interact with notifier-driven eviction and rebind resume.
- D3cold decisions feed PCI runtime idle/suspend behavior.

## Risks
- Suspend/resume ordering is fragile because display, GT, IRQ, BO eviction, PCODE, and PXP have cross-dependencies.
- Runtime PM callbacks can deadlock if callers hold locks that callbacks need; this file uses lockdep maps to expose those inversions.
- D3cold with local memory requires correct eviction/restore and threshold decisions.
- PM notifier failure paths keep a runtime PM reference until post-suspend; reference balance is critical.
- There is a duplicated `xe_i2c_pm_resume(xe, true)` call in system resume and duplicated runtime-suspend trace call, which may be intentional or a bug signal to inspect.

## Test/Build Signals
- `ALLOW_ERROR_INJECTION()` covers early PM init.
- Lockdep coverage is a major signal for runtime PM helper correctness.
- Runtime validation includes S2idle/S3/S4, runtime suspend/resume with D3hot and D3cold, VRAM-threshold toggling, display recovery, BO restore, and SR-IOV VF CCS resume.
