# Research: sources/linux/drivers/gpu/drm/xe/xe_device.h

## Purpose
`xe_device.h` is the public helper/prototype header for the top-level Xe DRM device. It exposes conversions from DRM, PCI, TTM, and kernel device objects to `struct xe_device`, helper iteration macros for tiles and GTs, device capability predicates, wedged-state accessors, and lifecycle entry points implemented elsewhere.

## Important APIs/data structures
The key APIs are `xe_device_create()`, `xe_device_probe_early()`, `xe_device_probe()`, `xe_device_remove()`, and `xe_device_shutdown()`. Inline helpers include `to_xe_device()`, `pdev_to_xe_device()`, `ttm_to_xe_device()`, `to_xe_file()`, `xe_device_get_root_tile()`, and `xe_device_get_gt()`. Capability helpers expose `xe_device_uc_enabled()`, `xe_device_has_msix()`, `xe_device_has_memirq()`, `xe_device_uses_memirq()`, `xe_device_has_lmtt()`, and `xe_device_wedged()`. It also declares address canonicalization, cache flush, wedged-mode validation, xe-file refcounting, and ASID-to-VM lookup.

## Control flow
Most logic is inline. `xe_device_get_gt()` bounds-checks the requested GT ID against `tile_count * max_gt_per_tile`, maps it to a tile, chooses primary or media GT from the modulo slot, and warns if the resolved GT has a mismatched ID or uninitialized type. The `for_each_tile`, `for_each_gt`, and typed variants build common traversal patterns on top of these helpers.

## Dependencies
This header depends on DRM utility/container helpers, `xe_device_types.h`, `xe_gt_types.h`, and SR-IOV helpers. It forward-declares `struct xe_vm` and relies on fields from `struct xe_device`, `struct xe_tile`, and `struct xe_gt`.

## Integration points
Every Xe subsystem that needs a device back pointer, GT lookup, capability test, or tile traversal includes this header. Sysfs, dma-buf, exec, forcewake, GGTT, and EU-stall paths in this work item all use its helpers.

## Risks
Incorrect `tile_count`, `max_gt_per_tile`, or GT initialization can make `xe_device_get_gt()` return NULL or assert. The helper assumes only two GT slots per tile are currently valid. Capability predicates encode policy decisions, so changing them can affect IRQ, SR-IOV, and memory-IRQ behavior broadly.

## Test/build signals
Build coverage comes from every Xe object that includes this central header. Runtime signals include DRM warnings from mismatched GT IDs/types, wedged-state behavior, and call sites that return `-EINVAL` when GT lookup fails.
