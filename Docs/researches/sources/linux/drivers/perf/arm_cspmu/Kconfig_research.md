# Research: sources/linux/drivers/perf/arm_cspmu/Kconfig

## Purpose
This Kconfig file defines the build-time configuration options for the Arm CoreSight Architecture System PMU driver and its NVIDIA and Ampere vendor backends.

## Important APIs/Data Structures
The important symbols are `ARM_CORESIGHT_PMU_ARCH_SYSTEM_PMU`, `NVIDIA_CORESIGHT_PMU_ARCH_SYSTEM_PMU`, and `AMPERE_CORESIGHT_PMU_ARCH_SYSTEM_PMU`. The base symbol is a tristate that depends on `ARM64 || COMPILE_TEST`. The vendor symbols are tristates that depend on the base symbol.

## Control Flow
Selecting the base symbol enables the generic CoreSight PMU architecture support. Selecting a vendor symbol enables vendor-specific sysfs events, formats, names, filters, and validation callbacks through the backend registration mechanism implemented in the C files. Vendor options cannot be enabled unless the generic driver is enabled.

## Dependencies
The base driver is intended for Arm64 hardware but can be compile-tested on other architectures. NVIDIA and Ampere options depend only on the generic CoreSight PMU architecture driver within this Kconfig fragment.

## Integration Points
These symbols feed the `arm_cspmu/Makefile`, controlling whether `arm_cspmu.o`, `nvidia_cspmu.o`, and `ampere_cspmu.o` are built. They also control whether vendor modules can register with `arm_cspmu_impl_register()`.

## Risks
The vendor options are separate modules from the generic driver; if the base driver probes a device before the backend is loaded, the generic code may request the backend module and defer probing. Missing vendor selection falls back to generic CoreSight PMU behavior only when the implementer does not require specialized callbacks. The Ampere help text is specific to AmpereOne MCU PMU support, so future Ampere PMUs may need more precise Kconfig wording.

## Test/Build Signals
Build signals are visible through generated objects: `arm_cspmu_module.o` for the base symbol, `nvidia_cspmu.o` for NVIDIA, and `ampere_cspmu.o` for Ampere. Useful configurations include built-in base with modular vendor backends, all modular, and `COMPILE_TEST` builds.
