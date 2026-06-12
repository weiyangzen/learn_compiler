# Research: sources/linux/drivers/net/thunderbolt/Kconfig

## Purpose
This Kconfig file exposes the Thunderbolt/USB4 networking driver. The `USB4_NET` symbol enables networking over USB4 and Thunderbolt cables using the Apple ThunderboltIP-compatible protocol.

## Important APIs/data structures
The single configuration symbol is `USB4_NET`, a `tristate` with prompt `Networking over USB4 and Thunderbolt cables`. It depends on `USB4` and `INET`. The help text identifies the module name as `thunderbolt_net`.

There are no runtime APIs or C data structures in this file.

## Control flow
At configuration time, the prompt is available only when USB4 and INET support are enabled. The selected tristate value controls whether the Makefile builds `thunderbolt_net.o` built-in, as a module, or not at all.

## Dependencies
The explicit dependencies are `USB4` for Thunderbolt/USB4 service and ring APIs, and `INET` for IP networking support used by the driver. The C implementation also depends on the general networking stack and ethtool, but those are implicit in the networking driver context.

## Integration points
This file integrates with the local Makefile through `CONFIG_USB4_NET`. It also documents the module name userspace or distributions should load when Thunderbolt/USB4 cable networking is desired.

## Risks
Missing dependencies here would allow invalid builds if the driver is compiled without USB4 service APIs or IP networking helpers. Overly broad dependencies would unnecessarily hide the driver. The help text must stay aligned with the actual module target.

## Test/build signals
Build matrix checks should cover `USB4_NET=n`, built-in, and module configurations with `USB4` and `INET` enabled. Configuration tests should verify the prompt disappears when either dependency is disabled. Runtime smoke validation is loading `thunderbolt_net` and binding to a Thunderbolt network service.
