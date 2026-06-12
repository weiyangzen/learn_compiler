# Research: sources/linux/drivers/gpu/host1x/Kconfig

## Purpose
Defines configuration for NVIDIA Tegra host1x support and the optional command-stream security firewall.

## Important APIs/Data Structures
`TEGRA_HOST1X_CONTEXT_BUS` is an internal bool. `TEGRA_HOST1X` is the main tristate for the host1x driver, and `TEGRA_HOST1X_FIREWALL` controls command-stream firewall protection when host1x is enabled.

## Control Flow
Kconfig controls whether the host1x core and context bus are built. Enabling the main driver selects shared DMA buffer support, context bus support, and IOMMU IOVA support.

## Dependencies
The main driver depends on `ARCH_TEGRA` or compile testing. Selected dependencies match host1x's DMA buffer mapping, client bus, and IOMMU integration needs.

## Integration Points
This file drives `drivers/gpu/host1x/Makefile`, which builds `host1x.o` and optionally the context bus object.

## Risks
Disabling the firewall lowers command-stream validation coverage. Building under `COMPILE_TEST` can validate compilation but not hardware behavior.

## Test/Build Signals
`CONFIG_TEGRA_HOST1X=m/y` should build the host1x core. `CONFIG_TEGRA_HOST1X_CONTEXT_BUS` should produce `context_bus.o`.
