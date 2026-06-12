# Research: sources/linux/include/linux/host1x_context_bus.h

## Purpose
This small header conditionally exposes the host1x context device bus type used for Tegra host1x memory/context devices.

## Important APIs/Data Structures
The only exported symbol is `host1x_context_device_bus_type` when `CONFIG_TEGRA_HOST1X_CONTEXT_BUS` is enabled.

## Control Flow
There is no runtime control flow in the header. Consumers can reference the bus type only when the config symbol enables the declaration.

## Dependencies
It includes `linux/device.h` for `struct bus_type`.

## Integration Points
Host1x context-device code and drivers that bind to context bus devices use this declaration to register or match devices.

## Risks
The symbol is config-gated, so users must also be guarded or depend on the same Kconfig option. Unconditional references would fail to build when the context bus is disabled.

## Test/Build Signals
Build host1x configurations with `CONFIG_TEGRA_HOST1X_CONTEXT_BUS` enabled and disabled. Link errors around `host1x_context_device_bus_type` are the primary integration signal.
