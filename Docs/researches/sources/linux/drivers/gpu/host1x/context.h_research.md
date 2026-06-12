# Research: sources/linux/drivers/gpu/host1x/context.h

## Purpose
Declares memory-context list support and exposes stubs when host1x context devices are not enabled by configuration.

## Important APIs/data structures
`host1x_context_device_bus_type` and `struct host1x_memory_context_list` are declared, with init/free prototypes or no-op inline fallbacks depending on `CONFIG_IOMMU_API` and `CONFIG_TEGRA_HOST1X_CONTEXT_BUS`.

## Control flow
Consumers initialize a context list during host probe and free it on remove; when support is disabled, these calls return success and do nothing.

## Dependencies
Depends on kernel configuration, mutex/list state from the implementation, and the context bus object in `context_bus.c`.

## Integration points
Included by `dev.h` so every `struct host1x` carries a context list independent of feature availability.

## Risks
Callers must handle `-EOPNOTSUPP` from allocation when context support is absent, despite init succeeding through the stub path.

## Test/build signals
Compile-time signals are config matrix builds with and without IOMMU/context bus. Runtime signal is whether `host1x_memory_context_list_init()` discovers `iommu-map` entries.
