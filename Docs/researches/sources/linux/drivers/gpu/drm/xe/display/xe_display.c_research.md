# Research: sources/linux/drivers/gpu/drm/xe/display/xe_display.c

## Purpose
This file is the Xe driver's main integration layer for the shared Intel display subsystem. It probes display support, installs DRM hooks, initializes and registers display, handles display IRQ routing, and coordinates system/runtime power-management transitions.

## Important APIs/data structures
- Public lifecycle APIs include `xe_display_driver_probe_defer()`, `xe_display_driver_set_hooks()`, `xe_display_probe()`, `xe_display_init_early()`, `xe_display_init()`, `xe_display_register()`, and `xe_display_unregister()`.
- IRQ APIs include `xe_display_irq_handler()`, `xe_display_irq_enable()`, `xe_display_irq_reset()`, and `xe_display_irq_postinstall()`.
- PM APIs include suspend, shutdown, late suspend/shutdown, early resume, resume, runtime suspend, runtime suspend late, and runtime resume functions.
- `parent` is a `struct intel_display_parent_interface` that connects shared display code to Xe BO, DSB, frontbuffer, HDCP, initial-plane, IRQ, panic, pcode, RPM, and stolen-memory interfaces.

## Control flow
Probe checks `xe->info.probe_display`, asks the Intel display device layer to create an `intel_display`, registers managed cleanup, and disables modeset/atomic features if no display is present. Early init sets up opregion, DRAM data, bandwidth, runtime display info, and noirq/nogem display stages. Normal init probes the display driver and registers cleanup. Register/unregister toggle display driver registration and power domains. Suspend paths disable clients and polling, block HPD, suspend encoders, opregion, DMC, and power domains; resume reverses that sequence and reinitializes hardware.

## Dependencies
The file depends on DRM core/client helpers, PCI, ACPI sleep state helpers, shared Intel display modules, Xe module parameters, Xe display subinterfaces, IRQ register definitions, and the `struct xe_device` layout asserted by `INTEL_DISPLAY_MEMBER_STATIC_ASSERT`.

## Integration points
It is called by the Xe PCI/DRM device lifecycle and provides the parent interface consumed by shared Intel display code. It also integrates with DRM driver feature flags, fbdev probe hooks, IRQ synchronization, D3cold handling, HPD polling, DMC wakelocks, and panic display support.

## Risks
Every public path must respect `xe->info.probe_display`; missing that guard would touch absent display state. PM ordering is delicate because display register access depends on power domains, DMC, HPD, and opregion state. Runtime D3cold follows a different path than light runtime suspend. Cleanup work waits on outstanding CRTC commits and can expose ordering bugs if commits are leaked.

## Test/build signals
Build signals include successful linkage of all `xe_display_*_interface` objects and shared Intel display code. Runtime signals include successful probe/register logs, working modeset and hotplug, clean suspend/resume and runtime suspend/resume, display IRQ handling, fbdev setup when enabled, and no leftover display features when probe is disabled or no display is present.
