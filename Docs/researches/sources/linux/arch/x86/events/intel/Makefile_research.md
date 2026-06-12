# Research: sources/linux/arch/x86/events/intel/Makefile

## Purpose
This Makefile fragment declares which Intel x86 perf-event implementation objects are built and linked into the kernel, and which optional PMU subfeatures depend on Kconfig symbols. It is build wiring rather than runtime logic, but it defines which Intel perf capabilities are present in a given kernel image.

## Important APIs/Data Structures
- `obj-$(CONFIG_CPU_SUP_INTEL) += ...`: includes the core Intel perf PMU implementation objects when Intel CPU support is enabled.
- `obj-$(CONFIG_PERF_EVENTS_INTEL_UNCORE) += intel-uncore.o` with `intel-uncore-objs := ...`: aggregates multiple uncore implementation files into a composite object.
- `obj-$(CONFIG_PERF_EVENTS_INTEL_CSTATE) += intel-cstate.o` with `intel-cstate-objs := cstate.o`: conditionally enables the Intel C-state PMU module/object.

## Control Flow
There is no runtime control flow in this file. Its effective flow is Kbuild selection:
- If `CONFIG_CPU_SUP_INTEL` is enabled, Kbuild compiles and links `core.o`, `bts.o`, `ds.o`, `knc.o`, `lbr.o`, `p4.o`, `p6.o`, and `pt.o`.
- If `CONFIG_PERF_EVENTS_INTEL_UNCORE` is enabled, Kbuild builds `intel-uncore.o` from the listed uncore component objects.
- If `CONFIG_PERF_EVENTS_INTEL_CSTATE` is enabled, Kbuild builds `intel-cstate.o` from `cstate.o`.

## Dependencies
- Linux Kbuild variable conventions (`obj-*`, composite `*-objs` lists).
- Kconfig symbols controlling Intel CPU support, Intel uncore PMUs, and Intel C-state PMUs.
- The named object files must exist and expose link-compatible symbols to the larger x86 perf subsystem.

## Integration Points
- Controls whether `bts.c` from the same directory is compiled into the Intel x86 perf implementation.
- Determines whether Intel uncore and cstate PMU support become part of the final build.
- Acts as the bridge between architecture perf source files and the kernel build system.

## Risks
- Omitting an object here silently removes a feature from the build even if source code exists.
- Incorrect composite object membership for `intel-uncore.o` or `intel-cstate.o` would cause link-time failures or missing runtime functionality.
- Because this file is purely build wiring, mistakes can be under-tested unless configuration matrices explicitly cover the relevant Kconfig combinations.

## Test/Build Signals
- The primary signal is successful Kbuild compilation and linking under configurations that enable the listed symbols.
- Feature presence can be inferred from whether corresponding PMUs appear at runtime; for example, `bts.o` only exists when `CONFIG_CPU_SUP_INTEL=y`.
- Link errors or missing symbol failures would immediately surface if object lists and source files drift out of sync.
