# Research: sources/linux/drivers/gpu/drm/i915/i915_switcheroo.c

## Purpose
`i915_switcheroo.c` integrates i915 with the kernel VGA switcheroo framework for hybrid graphics systems. It registers callbacks that power the i915 GPU on or off and decide whether switching is currently allowed.

## Important APIs/data structures
The public functions are `i915_switcheroo_register()` and `i915_switcheroo_unregister()`. Static callbacks are `i915_switcheroo_set_state()` and `i915_switcheroo_can_switch()`, assembled into `struct vga_switcheroo_client_ops i915_switcheroo_ops`.

## Control flow
Registration passes the PCI device and callback table to `vga_switcheroo_register_client()`. A switch-on event sets DRM switch power state to changing, forces PCI D0, calls `i915_driver_resume_switcheroo()`, and marks the device on. A switch-off event suspends through `i915_driver_suspend_switcheroo()` and marks the device off. Switch eligibility requires initialized i915/display state and zero DRM open count.

## Dependencies
It depends on Linux `vga_switcheroo`, DRM print helpers, display device detection, driver suspend/resume helpers, PCI device conversion, and `i915_drv.h`.

## Integration points
Hybrid graphics power management, DRM open-count tracking, PCI power state, and i915 driver suspend/resume paths meet here.

## Risks
The open-count check is explicitly racy because taking the global DRM mutex would invert locks with driver load. Switching before DRM/display initialization is rejected to avoid invalid state transitions.

## Test/build signals
Build validates switcheroo callback signatures. Runtime signals include switcheroo registration success, power-state logs, suspend/resume behavior, and refusal to switch while DRM clients are open.
