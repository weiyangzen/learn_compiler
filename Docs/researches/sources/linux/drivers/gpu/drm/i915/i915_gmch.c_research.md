# Research: sources/linux/drivers/gpu/drm/i915/i915_gmch.c

## Purpose
This file manages the legacy GMCH bridge reference and MCHBAR setup/teardown for platforms that need chipset memory-controller registers exposed during i915 initialization.

## Important APIs/Data Structures
- `i915_gmch_bridge_setup()` finds the host bridge PCI device at domain bus 0 device/function 0:0 and registers a managed release action.
- `i915_gmch_bar_setup()` enables MCHBAR if required and records whether i915 must disable it later.
- `i915_gmch_bar_teardown()` disables MCHBAR if i915 enabled it and releases any allocated resource.
- Internal `i915->gmch.pdev`, `mch_res`, and `mchbar_need_disable` store state.
- `intel_alloc_mchbar_resource()` allocates/reserves MCHBAR address space when firmware/ACPI has not.

## Control Flow
Bridge setup obtains and stores a PCI device reference, then registers `pci_dev_put()` via DRM managed cleanup. MCHBAR setup skips Valleyview/Cherryview, checks whether MCHBAR is already enabled through either `DEVEN` for i915G/i915GM or the MCHBAR register for later platforms, and returns if already enabled. If disabled, it allocates or reuses address space, marks that teardown must disable it, and sets the enable bit.

Teardown clears the appropriate enable bit only when i915 enabled it, preserving firmware-enabled state. It then releases any resource allocated by i915.

## Dependencies
The file depends on PCI config-space access, optional PNP reserved-range checks, DRM managed actions, i915 platform macros, MCHBAR/DEVEN register definitions in `intel_pci_config.h`, and resource allocation helpers.

## Integration Points
`i915_driver_mmio_probe()` calls bridge setup before uncore MMIO and calls MCHBAR setup before runtime device-info initialization. `i915_driver_mmio_release()` tears MCHBAR down. Frequency and memory-detection paths can rely on MCHBAR availability after setup.

## Risks
Incorrectly disabling a firmware-enabled MCHBAR could break other firmware/platform code, so `mchbar_need_disable` is critical. Resource allocation may fail but setup tolerates that by leaving MCHBAR disabled. Config-space offsets differ by generation; wrong generation gating can write the wrong registers.

## Test/Build Signals
Build coverage checks PCI/PNP config dependencies. Runtime signals include successful bridge discovery during probe, no MCHBAR resource leaks after remove, and valid frequency/memory register reads on legacy platforms.
