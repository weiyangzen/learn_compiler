# Research: sources/linux/drivers/interconnect/samsung/exynos.c

## Purpose
This file implements a generic Exynos interconnect provider that bridges interconnect bandwidth requests into PM QoS minimum-frequency requests on Exynos bus/devfreq devices. It models each provider as a single interconnect node and optionally links that node to a parent interconnect provider described by the bus device's `interconnects` property.

## Important APIs/Data Structures
`struct exynos_icc_priv` stores the driver state: child platform device, one `icc_provider`, one `icc_node`, a `dev_pm_qos_request`, and a `bus_clk_ratio`. The provider uses `exynos_generic_icc_set`, `icc_std_aggregate`, and `exynos_generic_icc_xlate`. The default bus clock conversion divisor is `EXYNOS_ICC_DEFAULT_BUS_CLK_RATIO`, overridden by the device-tree property `samsung,data-clock-ratio`.

## Control Flow
Probe allocates private state, initializes the provider, creates an interconnect node using `pdev->id`, names it after the parent bus device node, reads the clock ratio, adds the node to the provider, registers a PM QoS min-frequency request on the parent bus device, optionally creates a link to a parent interconnect node, then registers the provider. `exynos_icc_get_parent()` parses the first `interconnects` phandle and resolves it through `of_icc_get_from_provider`. Bandwidth setting computes source and destination frequencies from `max(avg_bw, peak_bw) / bus_clk_ratio` and updates both PM QoS requests. Remove deregisters the provider and removes nodes.

## Dependencies
The driver depends on Linux interconnect provider APIs, OF phandle parsing, PM QoS, platform device support, and memory allocation helpers. It assumes a parent bus/devfreq device exists as `pdev->dev.parent` and that PM QoS min-frequency constraints are meaningful for that parent.

## Integration Points
The platform driver is named `exynos-generic-icc` and exposes `MODULE_ALIAS("platform:exynos-generic-icc")`. Integration is likely through Exynos bus devices that instantiate this platform child. The provider's OF xlate path accepts only specifiers whose node matches `priv->dev->parent->of_node`, keeping requests scoped to the backing bus device.

## Risks
The driver updates PM QoS for both source and destination in `set`; a failure updating the destination leaves the source request already changed. `exynos_generic_icc_xlate` compares against the parent OF node, so incorrectly structured platform devices or phandles will fail resolution. `bus_clk_ratio` defaults to 8, so missing or wrong device-tree ratios directly skew frequency constraints.

## Test/Build Signals
Build signals include successful compilation when `CONFIG_INTERCONNECT_EXYNOS` is enabled. Runtime signals include provider registration, creation of one node per Exynos bus provider, successful PM QoS request registration, successful optional parent link creation, and bandwidth requests causing expected min-frequency QoS changes on the bus/devfreq device.
