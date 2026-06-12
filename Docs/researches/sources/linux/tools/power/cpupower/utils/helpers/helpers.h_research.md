# Research: sources/linux/tools/power/cpupower/utils/helpers/helpers.h

## Purpose
This header is the shared utility contract for cpupower commands and monitors. It defines gettext macros, global command state, CPU vendor/capability metadata, architecture-specific helper prototypes, and CPU state/formatting helpers.

## Important APIs/Data Structures
Important data types include `enum cpupower_cpu_vendor` and `struct cpupower_cpu_info`. Important globals are `run_as_root`, `base_cpu`, `cpus_chosen`, `online_cpus`, `offline_cpus`, and `cpupower_cpu_info`. It declares MSR, PCI, boost, perf-bias, EPP, AMD pstate, CPUID, CPU state, and speed formatting helpers, with non-x86 inline stubs for x86-only features.

## Control Flow
The header has no runtime flow, but it controls compile-time feature availability. On x86 it includes libpci declarations and exposes real helper prototypes; on non-x86 it provides stub implementations that fail or return false/zero.

## Dependencies
It includes libintl/locale/stdbool, `helpers/bitmask.h`, and `<cpupower.h>`. On x86 it also includes `<pci/pci.h>`. The debug `dprint` macro depends on `be_verbose` when `DEBUG` is defined.

## Integration Points
Almost every cpupower utility includes this file. It is the central bridge between command implementations, CPU identification, sysfs/MSR/PCI helpers, and localized output.

## Risks
A stray `extern int be_verbose;` appears even outside the `DEBUG` block, which can create unnecessary symbol expectations depending on build configuration. The broad header encourages tight coupling to global state. Non-x86 stubs make code compile but can defer unsupported-feature errors to runtime paths.

## Test/Build Signals
Builds should be checked on x86 and non-x86 targets, with and without `DEBUG` and `NLS`. Runtime smoke tests should verify that unsupported architecture paths fail gracefully while common commands still work.
