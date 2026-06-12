# Research: sources/linux/drivers/gpu/drm/i915/display/intel_hotplug_irq.h

## Purpose
Declares the platform-specific hotplug IRQ API used by display interrupt dispatch and hotplug initialization.

## Important APIs and Data Structures
The header exposes IRQ acknowledge/handler functions for i9xx, IBX, ILK, BXT, Gen11, Xe LPDP PICA, ICP, and SPT paths. It also declares low-level hotplug interrupt update helpers, `intel_hpd_enable_detection()`, `intel_hpd_irq_setup()`, and `intel_hotplug_irq_init()`.

## Control Flow
Display IRQ code calls the appropriate handler after reading interrupt status. Initialization calls `intel_hotplug_irq_init()` to choose the platform callback table, while generic hotplug storm handling calls `intel_hpd_irq_setup()` to reprogram enabled masks after per-pin state changes.

## Dependencies
The header only requires Linux integer types and forward declarations of `struct intel_display` and `struct intel_encoder`. Actual register and platform logic lives in `intel_hotplug_irq.c`.

## Integration Points
It is consumed by generic hotplug code, parent display IRQ dispatch, and encoder setup paths that need to enable HPD detection for a single encoder.

## Risks
The API assumes callers pass platform-appropriate status values; using the wrong handler for a PCH/display generation will misdecode bits. The `_locked` update helper requires `display->irq.lock` to be held.

## Test and Build Signals
Build all display IRQ dispatch paths and run hotplug smoke tests on platforms representing each declared handler family.
