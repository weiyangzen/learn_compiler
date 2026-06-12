# Research: sources/linux/drivers/gpu/drm/i915/selftests/mock_gem_device.c

## Purpose
This file constructs and tears down a fake i915 GEM device for selftests. It creates a mock PCI device, DRM device, runtime PM setup, memory regions, GT, GGTT, and one mock render engine without requiring real GPU hardware.

## Important APIs/data structures
`mock_gem_device()` is the main factory. `mock_destroy_device()` releases devres and device references. `mock_device_flush()` drains mock engines and retires GT requests. The file defines a `mock_driver`, fake PM domain callbacks, `mock_info` device metadata, and a `mock_gt_probe()` helper.

## Control flow
Creation allocates a PCI device, opens a devres group, allocates `drm_i915_private`, copies module parameters, probes display, enables runtime PM, initializes mode config, memory regions, GEM MM, GT, mock uncore, TTM, workqueues, contexts, GGTT, and a mock engine. Error paths unwind in reverse. Destruction removes display and releases the devres group; DRM release handles deeper cleanup when `do_release` is set.

## Dependencies
It depends on i915 GT, request retirement, mock engine, memory region/TTM, mock GTT, mock uncore, mock contexts, mock GEM objects, DRM managed allocation, PM runtime, and optional IOMMU handling.

## Integration points
Many i915 GEM selftests use this as their device fixture.

## Risks
Initialization order is fragile because later components assume earlier mock fields are populated. A teardown mismatch can leak workqueues, GT state, or devres-owned objects.

## Test/build signals
A strong runtime signal is repeated create/destroy cycles with no leaks, warnings, stuck requests, or wedged GT state.
