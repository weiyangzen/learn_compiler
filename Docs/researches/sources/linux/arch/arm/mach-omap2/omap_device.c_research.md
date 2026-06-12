# Research: sources/linux/arch/arm/mach-omap2/omap_device.c

## Purpose
Implements the `omap_device` wrapper that binds one or more OMAP hardware modules (`omap_hwmod`) to a Linux `platform_device`, supplying common clock aliases, PM-domain hooks, runtime enable/idle transitions, hardreset operations, and DT-based device construction.

## Important APIs/Data Structures
- Core allocation/build helpers:
- `omap_device_alloc()`
- `omap_device_build_from_dt()`
- `omap_device_delete()`
- Runtime PM/device-control APIs:
- `omap_device_enable()`
- `omap_device_idle()`
- `omap_device_assert_hardreset()`
- `omap_device_deassert_hardreset()`
- PM-domain callbacks `_od_runtime_suspend`, `_od_runtime_resume`, `_od_suspend_noirq`, `_od_resume_noirq`.
- Notifier path `_omap_device_notifier_call()` plus init hooks `omap_device_init()` and `omap_device_late_init()`.

## Control Flow
At postcore init, the file registers a notifier on the platform bus. When a DT-backed platform device is added, `_omap_device_notifier_call()` invokes `omap_device_build_from_dt()`, which reads `ti,hwmods`, resolves `omap_hwmod` objects, allocates an `omap_device`, creates `clkdev` aliases for each main/optional clock, fixes unnamed resources, and installs either the real OMAP PM domain or a fail domain. Runtime PM then routes through `_od_runtime_suspend()` and `_od_runtime_resume()`, which bridge generic PM callbacks with `omap_device_idle()` and `omap_device_enable()`. A late init pass scans for enabled devices without drivers and idles them unless flagged `HWMOD_INIT_NO_IDLE`.

## Dependencies
- Linux platform bus, notifier, PM-domain, PM-runtime, DT, resource, clock, and slab support.
- OMAP hwmod framework for enable/idle/hardreset operations and module metadata.
- Shared SoC/common helpers from `common.h` and `soc.h`.

## Integration Points
- Bridges generic `platform_device` lifecycle with OMAP-specific hwmod and clock infrastructure.
- Device drivers interact indirectly through runtime PM and through `platform_device->archdata.od`.
- DT nodes with `ti,hwmods` are the primary construction input.

## Risks
- PM behavior depends on notifier ordering and driver bind/unbind events; state mismatches can leave devices enabled or wrongly suspended.
- Some DT devices intentionally skip the OMAP PM domain, especially SDMA or nodes handled by `ti-sysc`, so integration assumptions must stay aligned with broader platform evolution.
- Fail-domain fallbacks warn but do not recover missing hwmod metadata.

## Test/Build Signals
- `omap_postcore_initcall()` and `omap_late_initcall_sync()` show two-stage integration into boot.
- Runtime diagnostics include missing hwmods, clock alias failures, invalid state transitions, and no-driver late-idle warnings.
