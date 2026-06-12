# Research: sources/linux/arch/sh/kernel/cpu/sh4a/Makefile

## Purpose
This makefile defines the SH4A backend composition, selecting subtype setup files, clock backends, optional pinmux support, SMP support for SHX3, perf-event support, and hardware-breakpoint support.

## Important APIs/data structures
- `obj-$(CONFIG_CPU_SUBTYPE_...) += setup-...`: per-subtype platform setup selection.
- `clock-$(CONFIG_CPU_SUBTYPE_...) := clock-...`: one clock backend per supported SH4A subtype.
- `pinmux-$(CONFIG_CPU_SUBTYPE_...) := pinmux-...`: optional GPIOLIB pinmux registration objects.
- `smp-$(CONFIG_CPU_SHX3) := smp-shx3.o` and feature-gated `perf_event.o` / `ubc.o` inclusions.

## Control flow
- Kbuild evaluates the active CPU subtype and feature symbols, adds the selected setup object, clock backend, and optional pinmux/SMP/perf/UBC pieces.
- `obj-y += $(clock-y)` guarantees the chosen clock backend is linked for every supported subtype.
- `obj-$(CONFIG_GPIOLIB) += $(pinmux-y)` and other guarded lines inject optional functionality only when the feature is enabled.

## Dependencies
- SH4A Kconfig symbols for subtype and features.
- Assumes each named setup/clock/pinmux file exists and exports the expected init symbols.
- Some setups depend on companion files such as `serial-sh7722.o` or `intc-shx3.o`.

## Integration points
- Controls which SH4A SoC backend implements platform setup and clock registration.
- Encodes the relation between subtype, pinmux backend, and optional SMP/perf facilities.
- Determines whether hardware breakpoint support (`ubc.o`) is available in the final image.

## Risks
- Wrong subtype mapping can link a valid but incorrect backend, causing hardware-specific runtime bugs.
- Shared feature objects like `perf_event.o` apply across all SH4A builds and depend on consistent probe/clock behavior elsewhere.
- The makefile is the only place coupling `CONFIG_CPU_SUBTYPE_*` to the right clock backend, so drift here is high impact.

## Test/build signals
- Primary signal is successful Kbuild resolution across the SH4A config matrix.
- Link failures catch missing companion objects, but wrong-object selection often requires hardware boot testing to detect.
- Validation should include subtype-specific boot plus optional pinmux, SMP, perf, and UBC smoke tests.

