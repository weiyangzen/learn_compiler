# Research: sources/linux/drivers/platform/surface/aggregator/Makefile

## Purpose
This Makefile builds the Surface Aggregator core module from its implementation objects and conditionally includes the SSAM bus.

## Important APIs and Data Structures
- `CFLAGS_core.o = -I$(src)` allows `include/trace/define_trace.h` to include the local `trace.h`.
- `obj-$(CONFIG_SURFACE_AGGREGATOR) += surface_aggregator.o` defines the aggregate module/built-in target.
- `surface_aggregator-y` includes `core.o`, `ssh_parser.o`, `ssh_packet_layer.o`, `ssh_request_layer.o`, and `controller.o`.
- `surface_aggregator-$(CONFIG_SURFACE_AGGREGATOR_BUS) += bus.o` conditionally links bus support.

## Control Flow
Kbuild composes `surface_aggregator.o` from the listed objects when `CONFIG_SURFACE_AGGREGATOR` is enabled. Conditional expansion adds `bus.o` only when the SSAM bus config is enabled.

## Dependencies
- Config symbols come from `aggregator/Kconfig`.
- Trace include behavior depends on local include path setup for `core.o`.
- Several listed objects are outside this work item but are required for the final aggregate target.

## Integration Points
- Called from the parent Surface Makefile via `obj-$(CONFIG_SURFACE_AGGREGATOR) += aggregator/`.
- Links the bus, controller, protocol parser, packet layer, request layer, and serdev core into one logical Surface Aggregator module.

## Risks
- Removing the local include flag can break tracepoint generation.
- Conditional omission of `bus.o` must stay aligned with stub behavior in `bus.h`.
- Since the module is aggregated, link errors can arise from missing exports across the included implementation objects.

## Test and Build Signals
- Building with `CONFIG_SURFACE_AGGREGATOR=m` should produce the `surface_aggregator` module.
- Building with `CONFIG_SURFACE_AGGREGATOR_BUS=n` should omit `bus.o` and rely on inline stubs.
- Tracepoint compilation validates `CFLAGS_core.o`.
