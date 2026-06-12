# Research: sources/linux/include/linux/device/devres.h

## Purpose
`device/devres.h` declares device-managed resource allocation and cleanup helpers. It lets drivers attach allocations and actions to a `struct device` so resources are released automatically on detach or explicit group release.

## Important APIs/data structures
Callback types are `dr_release_t` and `dr_match_t`. Core APIs include `__devres_alloc_node()`, `devres_alloc()`, `devres_alloc_node()`, `devres_free()`, `devres_add()`, `devres_find()`, `devres_get()`, `devres_remove()`, `devres_destroy()`, and `devres_release()`. Group APIs are `devres_open_group()`, `devres_close_group()`, `devres_remove_group()`, and `devres_release_group()`.

Managed allocation helpers include `devm_kmalloc()`, `devm_kzalloc()`, array and realloc variants with overflow checks, `devm_kfree()`, memcpy/string/asprintf helpers, per-CPU allocation, free-page helpers, I/O remap helpers, and custom action add/remove/release helpers.

## Control flow
Drivers allocate resources with devm/devres APIs during probe. The resource is linked to the device's devres list and released automatically when the device unbinds or when a group/action is explicitly released. `devm_add_action_or_reset()` runs the action immediately if registration fails.

## Dependencies
It depends on error pointers, GFP/NUMA types, overflow helpers, percpu support, bug warnings, resources, I/O memory support, and `CONFIG_HAS_IOMEM` for remap helpers.

## Integration points
It integrates probe-time driver allocation with driver-core lifetime. It is included by `device.h`, and many subsystems layer typed devm helpers on top of these primitives.

## Risks
Devres ownership belongs to the device; manually freeing managed resources or keeping pointers beyond unbind can cause use-after-free. Array helpers guard multiplication overflow, but callers must still validate sizes. I/O remap helpers return IOMEM error pointers when unsupported.

## Test/build signals
Build signals include `CONFIG_HAS_IOMEM` enabled/disabled and users compiling against managed helpers. Runtime signals include probe failure unwinding, detach cleanup ordering, group release behavior, custom action reset-on-failure, and leak-free devm allocation tests.
