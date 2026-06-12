# Research: sources/linux/drivers/platform/x86/intel/pmt/Makefile

## Purpose
The PMT `Makefile` maps PMT Kconfig symbols to kernel objects and module composition. It is the build glue for the Intel Platform Monitoring Technology class, telemetry, crashlog, discovery, and KUnit test drivers.

## Important APIs/Data Structures
- `obj-$(CONFIG_INTEL_PMT_CLASS) += pmt_class.o` with `pmt_class-y := class.o`.
- `obj-$(CONFIG_INTEL_PMT_TELEMETRY) += pmt_telemetry.o` with `telemetry.o`.
- `obj-$(CONFIG_INTEL_PMT_CRASHLOG) += pmt_crashlog.o` with `crashlog.o`.
- `obj-$(CONFIG_INTEL_PMT_DISCOVERY) += pmt_discovery.o` with `discovery.o features.o`.
- `obj-$(CONFIG_INTEL_PMT_KUNIT_TEST) += pmt-discovery-kunit.o` with `discovery-kunit.o`.

## Control Flow
The build system evaluates each `CONFIG_*` symbol and includes the corresponding object or module. Compound `*-y` lines define which source files are linked into each module object.

## Dependencies
Dependencies are controlled by `Kconfig`; this file assumes those symbols are already valid. It depends on the standard kbuild object naming conventions.

## Integration Points
`class.c`, `crashlog.c`, and `discovery-kunit.c` from this work item are built through this Makefile. `telemetry.o`, `discovery.o`, and `features.o` are not in the requested source list but are named as build partners for the PMT subsystem.

## Risks
Object/module names are user-visible for module loading and logs, so renames can break tooling. The KUnit module uses a hyphenated target name while most others use underscores, which must match Kbuild conventions exactly.

## Test/Build Signals
Successful `make` with the corresponding PMT configs enabled is the direct signal. The produced module names should align with Kconfig help text, especially `intel_pmt_class`, `intel_pmt_crashlog`, and `pmt-discovery-kunit`.
