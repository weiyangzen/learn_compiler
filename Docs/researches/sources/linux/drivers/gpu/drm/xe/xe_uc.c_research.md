# Research: sources/linux/drivers/gpu/drm/xe/xe_uc.c

## Purpose
`xe_uc.c` orchestrates Xe microcontroller lifecycle operations for GuC, HuC, GSC, and WOPCM. It coordinates initialization, firmware loading, reset/sanitize, suspend/resume, start/stop, SR-IOV VF behavior, and wedged-state declaration.

## Important APIs/Data Structures
The central object is `struct xe_uc`, embedded in `struct xe_gt` and containing GuC, HuC, GSC, and WOPCM sub-objects. Public APIs include `xe_uc_init_noalloc()`, `xe_uc_init()`, `xe_uc_init_post_hwconfig()`, `xe_uc_load_hw()`, `xe_uc_reset_prepare()`, `xe_uc_stop_prepare()`, `xe_uc_stop()`, `xe_uc_start()`, `xe_uc_suspend_prepare()`, `xe_uc_suspend()`, runtime suspend/resume, `xe_uc_sanitize_reset()`, and `xe_uc_declare_wedged()`.

## Control Flow
Early init initializes GuC noalloc state. Full init initializes GuC/HuC/GSC even when uC is disabled so firmware states become disabled, then initializes WOPCM and minimal GuC load for hwconfig when uC is enabled and not an SR-IOV VF. Post-hwconfig sanitizes/resets and initializes GuC, HuC, and GSC post-hwconfig paths. Hardware load differs for VFs: VFs reset, enable communication, connect to PF, mark submission enabled, enable opt-in features, and record default LRCs; PF/native paths upload HuC then GuC, enable communication, record LRCs, run GuC post-load/PC/RC/activity setup, authenticate HuC non-fatally, and start async GSC load.

## Dependencies
The file depends on Xe device/GT helpers, GuC/HuC/GSC subsystems, GuC power/control and RC modules, GuC engine activity, SR-IOV VF integration, WOPCM setup, and assert/print helpers.

## Integration Points
GT/device initialization and reset paths call the init/load/reset functions. Power-management paths call suspend prepare, suspend, runtime suspend, and runtime resume. Wedged handling delegates to GuC. The uC layer is the high-level integration point between firmware loading and submission/power-management subsystems.

## Risks
Call order is critical: communication must be enabled before PF/VF connection and post-load interactions, and default LRC recording must occur after firmware communication is usable. HuC authentication failure is logged but not fatal, so features depending on HuC must tolerate absence. `uc_reset_wait()` loops until reset prepare succeeds, which relies on GuC reset wait/prepare eventually making progress.

## Test/Build Signals
Build validates subsystem prototypes. Runtime signals include successful uC init/load logs, GuC communication availability, default LRC recording, PC/RC start success, HuC authentication status, GSC async load progress, and suspend/resume without wedging.
