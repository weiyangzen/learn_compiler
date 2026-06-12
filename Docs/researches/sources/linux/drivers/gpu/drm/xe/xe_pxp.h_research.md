# Research: sources/linux/drivers/gpu/drm/xe/xe_pxp.h

## Purpose
Declares the public PXP interface consumed by the rest of the Xe driver.

## Important APIs/Data Structures
- Capability/readiness: `xe_pxp_is_supported()`, `xe_pxp_is_enabled()`, `xe_pxp_get_readiness_status()`.
- Lifecycle: `xe_pxp_init()`, `xe_pxp_irq_handler()`, `xe_pxp_pm_suspend()`, `xe_pxp_pm_resume()`.
- Queue enrollment: `xe_pxp_exec_queue_set_type()`, `xe_pxp_exec_queue_add()`, `xe_pxp_exec_queue_remove()`.
- Protected object validation: `xe_pxp_key_assign()`, `xe_pxp_bo_key_check()`, `xe_pxp_obj_key_check()`.

## Control Flow
The header does not implement control flow, but it defines the call surface used during device probe, IRQ handling, PM transitions, exec queue setup/teardown, and protected BO validation.

## Dependencies
Forward-declares `drm_gem_object`, `xe_bo`, `xe_device`, `xe_exec_queue`, and `xe_pxp`; includes only Linux type definitions.

## Integration Points
Included by PXP implementation, query handling, debugfs, submit helpers, and any code that needs to test or enforce protected object state.

## Risks
Callers must handle `xe->pxp == NULL` by using the enable/readiness helpers. Misusing queue add/remove can leak runtime PM references because successful adds are balanced by removal.

## Test/Build Signals
Header build coverage comes from all translation units that include it. API consistency is checked by compiler type checking across PXP, query, exec queue, and BO users.
