# Research: sources/linux/drivers/spmi/spmi-devres.c

## Purpose
This file provides device-resource-managed wrappers for SPMI controller allocation and registration. It lets controller drivers bind SPMI controller lifetime to a parent `struct device` without manually balancing all error-path puts/removes.

## Important APIs/data structures
The exported APIs are `devm_spmi_controller_alloc()` and `devm_spmi_controller_add()`. Local devres release callbacks are `devm_spmi_controller_release()` and `devm_spmi_controller_remove()`. The devres payload is a stored `struct spmi_controller *` pointer.

## Control flow
`devm_spmi_controller_alloc()` allocates a devres slot with a release callback, calls `spmi_controller_alloc(parent, size)`, stores the returned controller pointer in the devres slot, and adds the resource to the parent. If allocation fails, it frees the devres slot and returns the error pointer.

`devm_spmi_controller_add()` allocates a devres slot with a remove callback, calls `spmi_controller_add(ctrl)`, and on success stores the controller pointer and adds the resource. If registration fails, it frees the devres slot and returns the registration error. On parent device teardown, the add resource removes the controller and the allocation resource eventually drops the controller reference.

## Dependencies
This file depends on the generic device resource API, the SPMI core functions `spmi_controller_alloc()`, `spmi_controller_put()`, `spmi_controller_add()`, and `spmi_controller_remove()`, kernel allocation flags, and exported-symbol/module infrastructure.

## Integration points
SPMI controller drivers such as the Apple and Hisilicon drivers use these helpers in probe paths to simplify cleanup. The helpers are built whenever `CONFIG_SPMI` is enabled, so controller modules can rely on them with the core framework.

## Risks
The two helpers manage allocation and registration as separate devres entries, so callers should still call them in the normal order: allocate first, initialize callbacks, add second. Passing a controller not associated with the parent device into `devm_spmi_controller_add()` would still register a remove action on that parent, which could make teardown ordering surprising. The helpers do not mark a controller as devm-allocated themselves beyond the underlying SPMI core behavior, so their correctness depends on the core allocation/removal reference contract.

## Test/build signals
Build coverage requires `CONFIG_SPMI` and public `<linux/spmi.h>` declarations. Runtime signals include successful allocation returning a non-error controller, automatic `spmi_controller_put()` on probe failure after allocation, automatic `spmi_controller_remove()` after successful add, correct cleanup ordering under devres, and exported GPL symbols resolving for controller modules.
