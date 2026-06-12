# Research: sources/linux/drivers/gpu/drm/xe/xe_pm.h

## Purpose
`xe_pm.h` declares Xe power-management lifecycle, runtime-PM, D3cold, and suspend-blocking helpers, plus scope-guard helpers for runtime PM references.

## Important APIs/Data Structures
- `DEFAULT_VRAM_THRESHOLD` is the default D3cold VRAM-use threshold in MiB.
- System PM: `xe_pm_suspend()` and `xe_pm_resume()`.
- Lifecycle: `xe_pm_init_early()`, `xe_pm_init()`, `xe_pm_fini()`, and `xe_pm_module_init()`.
- Runtime PM: get/put and conditional get helpers, suspend/resume callbacks, and suspended-state query.
- D3cold helpers: `xe_pm_set_vram_threshold()` and `xe_pm_d3cold_allowed_toggle()`.
- `DEFINE_GUARD` and `DEFINE_GUARD_COND` declarations create scope-based runtime PM guards.

## Control Flow
The header contributes inline guard behavior: entering a guard scope acquires the matching runtime PM reference and leaving scope releases it. Other runtime behavior is implemented in `xe_pm.c`.

## Dependencies
It includes Linux cleanup and runtime PM headers for guard macros and PM types, and forward-declares `struct xe_device`.

## Integration Points
- `xe_pci.c` uses PM lifecycle and callback helpers.
- Most user-facing or hardware-touching Xe paths include this header to acquire runtime PM references.
- SR-IOV code uses `guard(xe_pm_runtime)` and noresume references.

## Risks
- Guard choice matters: `_noresume` assumes an outer PM reference, while `_ioctl` can fail and must be checked.
- Manual get/put and guard-based references must not be mixed in ways that unbalance PM usage.
- `xe_pm_runtime_release_only` intentionally only releases, so it must only wrap paths where acquisition happened elsewhere.

## Test/Build Signals
- Compile coverage validates guard macro use under the kernel cleanup API.
- Runtime PM reference leak tests, lockdep, and suspend/resume stress are the main signals.
