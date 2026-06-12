# Research: sources/linux/drivers/gpu/drm/xe/xe_gt.c

## Purpose
`xe_gt.c` is the central lifecycle manager for an Xe GT. It allocates GT objects, initializes MMIO, forcewake, uC, engines, topology, MCR, sysfs, idle/frequency management, CCS mode, SR-IOV hooks, reset/restart flows, suspend/resume, runtime PM transitions, and helper lookups for hardware engines.

## Important APIs and Data Structures
Public APIs include `xe_gt_alloc`, `xe_gt_sanitize`, `xe_gt_init_early`, `xe_gt_init`, `xe_gt_mmio_init`, `xe_gt_record_user_engines`, reset/suspend/resume functions, `xe_gt_sanitize_freq`, hardware-engine lookup helpers, and `xe_gt_declare_wedged`. Important state includes `struct xe_gt`, `gt->uc`, `gt->mmio`, `gt->hw_engines`, `gt->ring_ops`, `gt->fence_irq`, `gt->reset.worker`, `gt->reg_sr`, `gt->default_lrc`, `gt->ordered_wq`, and SR-IOV/USM fields.

## Control Flow
Early init prepares SR-IOV PF/VF data, save-restore state, workarounds, tuning, forcewake, TLB invalidation, MOCS, MMIO, uC noalloc state, stats, early MCR, and PAT. Full init registers cleanup, sysfs, GT-forcewake initialization, idle and frequency sysfs, engine forcewake, all-forcewake initialization, user-engine masks, EU stall, and VF init. GT-forcewake init brings up uC, topology, MCR, host L2 VRAM/compression workarounds, GGTT/LMTT, IRQs, engine early state, class sysfs, CCS mode sysfs, GMD ID, and early workaround programming. All-forcewake init applies MCR defaults, workarounds, clock, MOCS, execlist, engines, uC post-hwconfig/load, CCS mode, and SR-IOV PF hardware init. Reset queues a runtime-PM-held worker that sanitizes submission, stops uC, performs GT reset with GSC workaround, reloads uC, reapplies registers and CCS mode, restores frequencies, and restarts SR-IOV PF state.

## Dependencies
This file depends on nearly every GT subsystem: forcewake, MMIO, GuC/HuC/uC, GSC, MCR, topology, engines, LRC, ring ops, GGTT, LMTT, MOCS, PAT, pagefault, TLB invalidation, scheduler jobs, runtime PM, sysfs, SR-IOV PF/VF, workarounds, tuning, WOPCM, and register ABI headers.

## Integration Points
Tile setup allocates GTs through `xe_gt_alloc`. Device init drives early and full init. uC code calls into GSC and GuC paths. Debugfs/sysfs modules expose GT state. SR-IOV PF/VF modules hook early init, hardware init, reset restart, and stop preparation. Power-management code calls suspend/resume/runtime suspend/runtime resume. Engine and userspace query paths use hardware-engine lookup and user-engine masks.

## Risks
Ordering is critical: MMIO and forcewake must be initialized before register-heavy subsystems; uC load must happen after hwconfig; CCS mode sysfs must wait for engine early init; reset must stop/restore uC and SR-IOV state carefully. Runtime PM references around queued reset work must be paired. GT reset failure wedges the device. GSC firmware can survive reset, but reset uses GSC-specific workaround when loaded. Default LRC recording submits jobs and copies LRC memory, so queue/fence failures can block initialization. VF and PF paths diverge, with different reset and workqueue behavior.

## Test and Build Signals
Build signals include successful compilation across PF/VF, GuC, GSC, CCS, and non-SR-IOV configurations. Runtime validation includes GT init logs, engine discovery, default LRC dumps, successful GT reset via debugfs, suspend/resume and runtime PM cycles, CCS mode changes, and no leaked runtime PM reference after failed or canceled reset work.
