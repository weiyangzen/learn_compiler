# Research: sources/linux/drivers/hwtracing/coresight/Kconfig

## Purpose

This Kconfig file defines the CoreSight tracing framework and selectable CoreSight component drivers. It covers the core framework, links, sinks, trace sources, CPU debug, CTI, TRBE, Ultrasoc SMB, TPDM/TPDA, dummy devices, KUnit tests, and TNOC support.

## Important APIs/data structures

The primary symbol is `CORESIGHT`, a tristate menuconfig depending on ARM or ARM64 and on OF or ACPI. It selects `ARM_AMBA`, `PERF_EVENTS`, and `CONFIGFS_FS`. Component symbols include `CORESIGHT_LINKS_AND_SINKS`, `CORESIGHT_LINK_AND_SINK_TMC`, `CORESIGHT_CATU`, `CORESIGHT_SINK_TPIU`, `CORESIGHT_SINK_ETBV10`, `CORESIGHT_SOURCE_ETM3X`, `CORESIGHT_SOURCE_ETM4X`, `ETM4X_IMPDEF_FEATURE`, `CORESIGHT_STM`, `CORESIGHT_CTCU`, `CORESIGHT_CPU_DEBUG`, `CORESIGHT_CPU_DEBUG_DEFAULT_ON`, `CORESIGHT_CTI`, `CORESIGHT_CTI_INTEGRATION_REGS`, `CORESIGHT_TRBE`, `ULTRASOC_SMB`, `CORESIGHT_TPDM`, `CORESIGHT_TPDA`, `CORESIGHT_DUMMY`, `CORESIGHT_KUNIT_TESTS`, and `CORESIGHT_TNOC`.

## Control flow

Kconfig exposes `CORESIGHT` first. If selected, the component options become visible. Several options select or depend on other CoreSight symbols to ensure valid trace topologies: TMC depends on links/sinks, CATU depends on TMC, ETM sources select links/sinks, TRBE depends on ARM64 ETM4x, TPDM selects links/sinks and TPDA, and CPU debug default-on depends on CPU debug.

## Dependencies

Architecture dependencies are central. ETM3x excludes ARM64, ETM4x requires ARM64, STM depends on supported ARM/ARM64 CPUs and selects generic STM, CPU debug depends on DEBUG_FS, TRBE depends on ARM64 plus ETM4x, and Ultrasoc SMB depends on ACPI or compile-test plus ARM64 links/sinks. KUnit tests depend on KUnit and default to `KUNIT_ALL_TESTS`.

## Integration points

The symbols are consumed by `drivers/hwtracing/coresight/Makefile` to build the corresponding objects and modules. The options also describe runtime integration with perf, configfs, AMBA/platform devices, trace paths, sinks, links, and source components.

## Risks

Dependency mistakes can create invalid builds or unusable runtime topologies. Some help text documents modules names, so Makefile target names should remain aligned. Options like CTI integration registers explicitly expose potentially disruptive hardware registers and should remain opt-in. Feature symbols that select other drivers can enlarge builds unexpectedly if dependencies are too broad.

## Test/build signals

Kconfig tests should cover ARM and ARM64 configurations, OF and ACPI paths, module and built-in variants, and impossible combinations such as ETM3x on ARM64. Build signals are the expected CoreSight modules from the Makefile and successful KUnit test compilation when `CORESIGHT_KUNIT_TESTS` is enabled.
