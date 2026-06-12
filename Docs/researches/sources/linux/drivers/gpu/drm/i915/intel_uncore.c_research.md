# Research: sources/linux/drivers/gpu/drm/i915/intel_uncore.c

## Purpose
Implements i915 uncore MMIO access, forcewake domain management, platform forcewake/shadow register tables, unclaimed MMIO detection, MMIO mapping, and final hardware cleanup.

## Important APIs/data structures
Public APIs include `intel_uncore_setup_mmio()`, `intel_uncore_init_mmio()`, `intel_uncore_forcewake_get/put*()`, `intel_wait_for_register*()`, suspend/resume hooks, unclaimed MMIO helpers, and `intel_uncore_forcewake_for_reg()`. Key tables are `intel_forcewake_range` arrays and shadowed `i915_mmio_range` arrays.

## Control flow
Initialization maps MMIO, sanity-checks access, determines whether forcewake is needed, initializes forcewake domains, assigns read/write function tables, and registers PMIC bus notifiers. Register access functions assert runtime PM, take `uncore->lock`, optionally debug unclaimed MMIO, auto-acquire forcewake, perform raw IO, and trace. Suspend/fini reset or drop forcewake domains; fini can trigger driver FLR.

## Dependencies
Relies on GT engine masks, platform macros, runtime PM assertions, IOSF MBI, DRM managed actions, i915 wait helpers, tracepoints, and register definitions.

## Integration points
All i915 register access flows through the `intel_uncore_funcs` dispatch configured here. PXP, GT, display, IRQ, and selftest code depend on its read/write and wait helpers.

## Risks
Incorrect forcewake tables or GSI offsets can access powered-down registers. Timer-delayed forcewake release races are controlled by `uncore->lock`. MMIO returning all ones indicates severe device/BAR failure.

## Test/build signals
Selftests are included under `CONFIG_DRM_I915_SELFTEST`. Runtime signals include forcewake timeout errors, unclaimed register reports, MMIO sanity failures, FLR wait failures, and WARNs for inactive/active forcewake mismatches.
