# Research: sources/linux/drivers/media/common/videobuf2/Makefile

## Purpose

This Makefile maps Videobuf2 Kconfig symbols to build objects. It defines the common core object composition, conditionally includes tracing support when tracepoints are enabled, and lists the allocator and integration modules in Kconfig-name order.

## Important APIs and Data Structures

- `videobuf2-common-objs`: composite object list for `videobuf2-common.o`.
- Always included in `videobuf2-common-objs`: `videobuf2-core.o` and `frame_vector.o`.
- Conditionally included in `videobuf2-common-objs`: `vb2-trace.o` when `CONFIG_TRACEPOINTS=y`.
- `obj-$(CONFIG_VIDEOBUF2_CORE) += videobuf2-common.o`: builds the composite core module/object.
- Other `obj-$(CONFIG_...)` entries build `videobuf2-dma-contig.o`, `videobuf2-dma-sg.o`, `videobuf2-dvb.o`, `videobuf2-memops.o`, `videobuf2-v4l2.o`, and `videobuf2-vmalloc.o`.

## Control Flow

Kbuild expands the `obj-*` assignments based on resolved Kconfig values. If `CONFIG_VIDEOBUF2_CORE` is enabled, Kbuild links `videobuf2-common.o` from its object list. Before that list is finalized, the `ifeq ($(CONFIG_TRACEPOINTS),y)` block appends `vb2-trace.o` only for built-in tracepoint support. The remaining Videobuf2 components are independently included according to their `CONFIG_VIDEOBUF2_*` symbols.

## Dependencies

- Consumes Kconfig symbols declared in the adjacent `Kconfig`.
- Depends on Kbuild composite-object syntax using the `*-objs` variable naming convention.
- `vb2-trace.o` depends on kernel tracepoint support and the trace event declarations included by `vb2-trace.c`.
- `frame_vector.o` is part of the common object whenever core is enabled.

## Integration Points

- Driver Kconfig selections feed into this Makefile through `CONFIG_VIDEOBUF2_*`.
- `videobuf2-common.o` is the central integration product for Videobuf2 core users.
- The comment requires `obj-*` entries to stay alphabetically sorted by Kconfig name, which is a maintenance convention for future additions.
- Tracepoint integration is build-time gated; exported tracepoint symbols exist only when `CONFIG_TRACEPOINTS=y`.

## Risks

- Adding a new Kconfig symbol without a matching `obj-$(CONFIG_...)` entry prevents the implementation from building.
- Adding a new source to `videobuf2-common-objs` without considering module boundaries can change what all core users link.
- Trace support is only included for `CONFIG_TRACEPOINTS=y`; code must not assume `vb2-trace.o` is always present.
- Violating the sorted order convention increases merge friction and makes maintenance mistakes easier.

## Test and Build Signals

- Build with `CONFIG_VIDEOBUF2_CORE=y` or `m` should produce `videobuf2-common.o` containing `videobuf2-core.o` and `frame_vector.o`.
- Build with `CONFIG_TRACEPOINTS=y` should additionally compile `vb2-trace.o`.
- Enabling each allocator or helper Kconfig symbol should compile its matching single object.
- A useful maintenance check is comparing this file against Kconfig so every declared buildable symbol has an object entry where appropriate.
