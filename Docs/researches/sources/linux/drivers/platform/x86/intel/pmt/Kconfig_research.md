# Research: sources/linux/drivers/platform/x86/intel/pmt/Kconfig

## Purpose
`Kconfig` defines configuration symbols for Intel Platform Monitoring Technology drivers. It controls whether the PMT class, telemetry, crashlog, discovery, and KUnit test modules are built.

## Important APIs/Data Structures
- `CONFIG_INTEL_PMT_CLASS` is a hidden tristate selected by feature drivers and provides common sysfs infrastructure.
- `CONFIG_INTEL_PMT_TELEMETRY` depends on `INTEL_VSEC`, selects discovery and class support, and builds telemetry access.
- `CONFIG_INTEL_PMT_CRASHLOG` depends on `INTEL_VSEC` and selects the class driver.
- `CONFIG_INTEL_PMT_DISCOVERY` depends on `INTEL_VSEC` and selects the class driver.
- `CONFIG_INTEL_PMT_KUNIT_TEST` depends on discovery, KUnit, and has a telemetry dependency expression allowing tests whether telemetry is enabled or not.

## Control Flow
Kconfig has no runtime flow. During configuration, selecting telemetry, crashlog, or discovery pulls in the class support. Enabling KUnit tests adds the PMT discovery test module to the build when dependencies are satisfied.

## Dependencies
All hardware feature drivers depend on Intel VSEC because PMT devices are exposed through VSEC auxiliary devices. The test depends on KUnit and discovery.

## Integration Points
The symbols map directly to objects in the PMT `Makefile`. PMC code imports PMT telemetry symbols when using PMT endpoints for low-power requirement and die C6 reads, so configurations involving PMC multi-PMC telemetry depend on the PMT stack being available.

## Risks
The help text contains a typo in "Monitory" for telemetry but not a functional issue. Because `INTEL_PMT_CLASS` is hidden, feature drivers must keep selecting it. Incorrect dependency changes could produce link failures for modules importing PMT namespaces.

## Test/Build Signals
Build signals are visible through generated modules: `intel_pmt_class`, `intel_pmt_telemetry`, `intel_pmt_crashlog`, `pmt_discovery`, and `pmt-discovery-kunit`. KUnit coverage is controlled by `CONFIG_INTEL_PMT_KUNIT_TEST`.
