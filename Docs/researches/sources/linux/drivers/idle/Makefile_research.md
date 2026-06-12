# Research: sources/linux/drivers/idle/Makefile

## Purpose
This Makefile controls compilation for the `drivers/idle` subtree. In this subset it builds the Intel cpuidle driver and disables branch profiling instrumentation when branch profiling is configured.

## Important APIs/Data Structures
`ccflags-$(CONFIG_TRACE_BRANCH_PROFILING) += -DDISABLE_BRANCH_PROFILING` adds a compile define for this directory when trace branch profiling is enabled. `obj-$(CONFIG_INTEL_IDLE) += intel_idle.o` links the Intel idle driver when the Kconfig symbol is enabled.

## Control Flow
Kbuild expands conditional variables based on configuration. If `CONFIG_TRACE_BRANCH_PROFILING` is set, compilation gets `DISABLE_BRANCH_PROFILING`. If `CONFIG_INTEL_IDLE` is set, `intel_idle.o` is added to built objects.

## Dependencies
The Makefile depends on Kbuild variable semantics and the `CONFIG_INTEL_IDLE` symbol defined in the adjacent Kconfig file. The comment indicates branch profiling is incompatible with noinstr-safe code expectations.

## Integration Points
This file links Kconfig selection to the actual `intel_idle.c` object. It also influences compiler flags for sources in `drivers/idle`.

## Risks
The branch-profiling define applies directory-wide, so future files in this directory would inherit it. If `CONFIG_INTEL_IDLE` is unset, no idle driver object from this Makefile is built.

## Test/Build Signals
Build signals include `intel_idle.o` appearing only with `CONFIG_INTEL_IDLE=y` and compile commands containing `-DDISABLE_BRANCH_PROFILING` only when `CONFIG_TRACE_BRANCH_PROFILING` is active.
