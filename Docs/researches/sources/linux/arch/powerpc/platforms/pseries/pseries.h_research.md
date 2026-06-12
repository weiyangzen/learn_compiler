# Research: sources/linux/arch/powerpc/platforms/pseries/pseries.h

## Purpose
This header centralizes pseries-local declarations that are shared across the platform implementation files. It defines the public surface for exception handlers, DLPAR hooks, PCI helpers, CMO accessors, RNG/suspend/security helpers, and a few small inline fallbacks when optional configs are disabled.

## Important APIs/Data Structures
- Exception and SMP declarations: `pSeries_system_reset_exception()`, `pSeries_machine_check_exception()`, `pseries_machine_check_realmode()`, `smp_init_pseries()`, and `smp_query_cpu_stopped()`.
- DLPAR declarations for connector configuration, attach/detach, DRC acquire/release, and post-mobility fixup.
- Optional inline fallbacks for `dlpar_memory()`, `dlpar_hp_pmem()`, and `dlpar_cpu()` when hotplug configs are disabled.
- Accessors for cooperative memory overcommit state: `cmo_get_primary_psp()`, `cmo_get_secondary_psp()`, and `cmo_get_page_size()`.

## Control Flow
As a header, it does not execute control flow directly, but it strongly shapes cross-file control flow by defining which helpers are callable between pseries translation units and by providing config-dependent inline stubs that collapse unsupported paths to `-EOPNOTSUPP` or no-op behavior.

## Dependencies
It depends on generic OF, interrupt, RTAS, and PCI forward declarations and on platform config symbols such as `CONFIG_SMP`, `CONFIG_MEMORY_HOTPLUG`, and `CONFIG_HOTPLUG_CPU`.

## Integration Points
Nearly every source file in this directory includes it. It is the local contract that ties setup, RAS, PCI, DLPAR, PMEM, suspend, and security-mitigation code together without introducing circular include chains.

## Risks
Because it concentrates subsystem-facing declarations, stale prototypes or mismatched config stubs here can silently break cross-file behavior. The inline `-EOPNOTSUPP` fallbacks are useful but can also mask missing feature wiring if callers do not log unsupported cases.

## Test/Build Signals
Header-level build signals are the conditional stubs and exported declarations consumed throughout the directory. There are no direct runtime signals; successful compilation and correct linkage of pseries source files are the primary validation points.
