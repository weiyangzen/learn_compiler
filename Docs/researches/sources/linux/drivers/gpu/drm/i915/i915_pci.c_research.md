# Research: sources/linux/drivers/gpu/drm/i915/i915_pci.c

## Purpose
This file defines i915 PCI device matching, per-platform `intel_device_info` tables, probe/remove/shutdown hooks, force-probe gating, and PCI driver registration.

## Important APIs and Data Structures
It contains many static `struct intel_device_info` instances built from generation/platform feature macros, plus `pciidlist[]` mapping PCI IDs to those records. Public APIs are `i915_pci_register_driver()`, `i915_pci_unregister_driver()`, and `i915_pci_resource_valid()`. Internal helpers include `device_id_in_list()`, `id_forced()`, `id_blocked()`, `intel_mmio_bar_valid()`, and `i915_pci_probe()`.

## Control Flow
The PCI core matches `pciidlist[]` and calls `i915_pci_probe()`. Probe rejects unsupported force-probe-required devices unless explicitly forced, rejects IDs blocked by negated `force_probe`, taints the kernel when force-probing unsupported devices, ignores nonzero PCI functions, validates the MMIO BAR, defers if display dependencies are not ready, then calls `i915_driver_probe()`. Live and perf selftests run after probe; failures remove the driver and return errors. Remove calls `i915_driver_remove()` if probe stored driver data. Shutdown delegates to `i915_driver_shutdown()`.

## Dependencies
The file depends on Intel PCI ID macros, display probe deferral, i915 driver probe/remove/shutdown, module parameters, selftests, PCI resource helpers, and a broad set of platform feature definitions.

## Integration Points
`i915_module.c` registers this PCI driver during module initialization. Device info selected here drives most downstream GT, memory, display, power, and workaround behavior.

## Risks
Device table ordering matters because specific subsystem matches must precede general matches. Incorrect feature bits can misconfigure engines, memory regions, PAT/cache levels, PPGTT, runtime PM, or display capabilities. `force_probe` parsing must handle wildcard and negated entries correctly. BAR validation prevents binding to broken firmware resource assignments.

## Test/Build Signals
Build depends on all PCI ID macros and `intel_device_info` fields. Runtime validation includes probing representative generations, force-probe allow/block strings, MMIO BAR failure handling, deferred display probe, selftest failure cleanup, module unload, and shutdown paths.
