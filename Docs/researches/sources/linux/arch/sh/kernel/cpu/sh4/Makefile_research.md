# Research: sources/linux/arch/sh/kernel/cpu/sh4/Makefile

## Purpose
This makefile assembles the SH-4 backend, combining SH-4-specific objects with shared SH-3 exception/suspend assembly and optional FPU, store-queue, performance-event, clock, and subtype setup files.

## Important APIs/data structures
- `obj-y := probe.o common.o`: unconditional SH-4 backend objects.
- `common-y += $(addprefix ../sh3/, entry.o ex.o)`: reuses SH-3 entry/exception assembly for SH-4.
- Feature-gated object groups: `obj-$(CONFIG_SH_FPU)`, `obj-$(CONFIG_SH_STORE_QUEUES)`, `obj-$(CONFIG_PERF_EVENTS)`.
- Subtype setup mappings for SH7750/7751/7091/7760 and conditional `clock-y` selection when not building SH4A.

## Control flow
- Kbuild always includes SH-4 probe/common code and links in shared SH-3 entry/exception handlers.
- Optional FPU, suspend, store-queue, and perf objects are added when their config symbols are enabled.
- Subtype-specific setup objects are chosen by the active CPU subtype.
- `clock-y` injects `clock-sh4.o` only for non-SH4A builds.

## Dependencies
- Kbuild config variables for SH-4 subtype and feature selection.
- Assumes shared SH-3 assembly is valid for SH-4 exception/hibernation handling.
- Optional objects depend on the corresponding source files exporting expected symbols.

## Integration points
- Controls whether files like `fpu.c`, `softfloat.c`, `sq.c`, `perf_event.c`, and `setup-sh7760.c` are present in the final kernel.
- Encodes the reuse boundary between SH-4 and SH-3 low-level assembly.
- The subtype mapping determines which platform setup file provides devices and IRQ registration.

## Risks
- Shared assembly reuse can hide architecture-specific assumptions.
- A wrong subtype-to-setup mapping can produce runtime breakage without build failure.
- Conditional `clock-sh4.o` exclusion for SH4A means config changes alter which clock framework is active.

## Test/build signals
- Primary signal is successful Kbuild resolution and linkage under the matrix of SH-4 configs.
- Duplicate-symbol or unresolved-symbol failures would catch mapping mistakes early.
- Runtime coverage needs subtype boot tests plus feature-specific tests for FPU, perf, hibernation, and store queues.

