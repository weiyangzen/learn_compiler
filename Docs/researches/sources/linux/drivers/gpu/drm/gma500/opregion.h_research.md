# Research: sources/linux/drivers/gpu/drm/gma500/opregion.h

## Purpose
Provides ACPI-conditional declarations for the GMA500 OpRegion support layer.

## Important APIs/Data Structures
Declares `psb_intel_opregion_asle_intr()`, `psb_intel_opregion_init()`, `psb_intel_opregion_fini()`, `psb_intel_opregion_setup()`, and `psb_intel_opregion_enable_asle()` when `CONFIG_ACPI` is enabled. When ACPI is disabled, inline no-op stubs are provided.

## Control Flow
There is no runtime control flow in the ACPI-enabled branch. In the disabled branch, callers still compile and calls become no-ops with setup returning success.

## Dependencies
Depends on `CONFIG_ACPI` and a visible `struct drm_device` declaration from including context.

## Integration Points
Included by `psb_drv.h`, allowing driver load, chip setup, chip teardown, and interrupt paths to call OpRegion functions without local preprocessor guards.

## Risks
The disabled-ACPI setup stub returns 0, which makes "unsupported" indistinguishable from successful setup to callers. The header uses `extern inline`, which is less conventional than `static inline` for no-op stubs.

## Test/Build Signals
Compile in both ACPI-enabled and ACPI-disabled configurations. Runtime signals only exist with ACPI enabled and are produced by `opregion.c`.
