# Research: sources/linux/drivers/gpu/host1x/context_bus.c

## Purpose
Registers the private bus type used by synthetic host1x memory-context devices.

## Important APIs/data structures
`host1x_context_device_bus_type` names the bus `host1x-context`; `host1x_context_device_bus_init()` registers it at subsys init time.

## Control flow
During subsystem initialization the bus type is registered before host1x context devices are added by `context.c`.

## Dependencies
Uses Linux device-core bus registration and exports the bus symbol for context-device construction.

## Integration points
Memory-context devices attach to this bus so they can carry distinct DMA/IOMMU configuration while remaining children of host1x.

## Risks
If bus registration fails, context device creation cannot succeed. There is no matching unregister path in this file, so it relies on normal built-in/module lifecycle expectations.

## Test/build signals
Builds when `CONFIG_TEGRA_HOST1X_CONTEXT_BUS` is selected. Boot/probe success of context devices is the practical runtime signal.
