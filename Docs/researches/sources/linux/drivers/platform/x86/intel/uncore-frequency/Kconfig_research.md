# Research: sources/linux/drivers/platform/x86/intel/uncore-frequency/Kconfig

## Purpose
Defines Kconfig options for Intel uncore frequency control drivers.

## Important APIs/Data Structures
The menu depends on `X86_64 || COMPILE_TEST`. `INTEL_UNCORE_FREQ_CONTROL_TPMI` is a hidden tristate. `INTEL_UNCORE_FREQ_CONTROL` is the user-facing tristate and selects TPMI support when `INTEL_TPMI` is enabled.

## Control Flow
Selecting `INTEL_UNCORE_FREQ_CONTROL` causes the local Makefile to build the legacy/common uncore frequency modules and conditionally the TPMI module.

## Dependencies
Depends on x86-64 or compile-test builds, the Kconfig system, and optionally Intel TPMI.

## Integration Points
Feeds `uncore-frequency/Makefile`. The resulting driver exposes sysfs controls for supported server uncore frequency limits.

## Risks
The help text names the module `intel-uncore-frequency`, but common and TPMI support are separate objects. TPMI support is selected indirectly, so missing `INTEL_TPMI` changes available runtime coverage.

## Test/Build Signals
Configuration tests should verify module inclusion under `CONFIG_INTEL_UNCORE_FREQ_CONTROL` and TPMI object inclusion only when `CONFIG_INTEL_TPMI` allows selection.
