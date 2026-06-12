# Research: sources/linux/drivers/gpu/drm/i915/i915_driver.h

## Purpose
This header exposes the high-level i915 driver lifecycle and power-management interface to the rest of the driver and PCI glue. It also centralizes the public driver name and description strings used by the DRM driver object.

## Important APIs/Data Structures
- `DRIVER_NAME` is `"i915"` and `DRIVER_DESC` is `"Intel Graphics"`.
- `extern const struct dev_pm_ops i915_pm_ops` exports the PM callback table defined in `i915_driver.c`.
- `i915_driver_probe()`, `i915_driver_remove()`, and `i915_driver_shutdown()` are the main PCI lifecycle entry points.
- `i915_driver_suspend_switcheroo()` and `i915_driver_resume_switcheroo()` provide VGA switcheroo suspend/resume handling.
- `i915_driver_parent_interface()` returns the display parent interface used by split display code.
- `i915_print_iommu_status()` prints IOMMU status through a DRM printer.

## Control Flow
The header does not implement control flow. It declares entry points that are implemented in `i915_driver.c` and called by PCI, PM, switcheroo, display, and diagnostic paths. The declarations keep the driver-facing ABI narrow: lifecycle operations use `struct pci_dev`, `struct pci_device_id`, and `struct drm_i915_private`, while display integration is hidden behind `struct intel_display_parent_interface`.

## Dependencies
It includes `<linux/pm.h>` for `pm_message_t` and forward declares PCI, DRM-private, DRM-printer, and display-parent types. Consumers must include more specific headers when dereferencing those types.

## Integration Points
This file is included by code that needs to call top-level probe/remove/shutdown logic or register `i915_pm_ops`. Display code uses the parent-interface declaration without depending on the full driver implementation. Diagnostics use `i915_print_iommu_status()` to share common output formatting.

## Risks
Changing names, signatures, or the exported PM object breaks driver registration and internal call sites. Because this header is a top-level contract, adding heavy includes here can increase compile coupling across the i915 tree.

## Test/Build Signals
Build failures in PCI registration, PM setup, or display-parent integration would catch signature drift. Runtime validation comes from probe/remove, suspend/resume, switcheroo, and debug output paths that call these declarations.
