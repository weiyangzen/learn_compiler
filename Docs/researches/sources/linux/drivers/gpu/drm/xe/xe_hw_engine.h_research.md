# Research: sources/linux/drivers/gpu/drm/xe/xe_hw_engine.h

## Purpose
`xe_hw_engine.h` declares the hardware engine management API and default scheduler timing bounds used by the Xe driver.

## Important APIs/Data Structures
- Kconfig-backed constants define job timeout, timeslice, and preemption timeout defaults and min/max bounds.
- Lifecycle APIs initialize engines early and fully.
- Runtime APIs handle IRQs, enable rings, read timestamps, do engine-relative MMIO access, and map engines to force-wake domains.
- Query/diagnostic APIs expose per-class masks, reservation status, class strings, UAPI class-instance lookup, and snapshot capture/print/free.

## Control Flow
- GT init calls early init to populate engine metadata and full init to allocate runtime resources.
- Submission and interrupt code use ring enablement, IRQ handling, and timestamp/MMIO helpers after init.
- UAPI validation and queue placement use lookup, class masks, and reservation checks.
- Debug paths capture and print snapshots.

## Dependencies
- Includes `xe_hw_engine_types.h` and forward-declares DRM printer, UAPI engine class instance, device, and exec queue types.
- Constants depend on optional `CONFIG_DRM_XE_*` settings.

## Integration Points
- Included by GT initialization, scheduler/submission, IRQ, debug, and UAPI-facing code.
- The default timing constants are consumed by engine-class sysfs and early engine initialization.

## Risks
- Changing default bounds affects sysfs validation and scheduler behavior.
- Engine MMIO helpers require callers to hold the correct force-wake domain, as documented in implementation.
- Lookup uses UAPI class values and must remain synchronized with internal class mapping.

## Test/Build Signals
- Build validation includes Kconfig combinations for timeout constants.
- Runtime validation includes successful engine init, sysfs timing defaults, engine lookup from UAPI instances, and IRQ/fence handling.
