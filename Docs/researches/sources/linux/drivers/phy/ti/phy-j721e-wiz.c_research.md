# Research: sources/linux/drivers/phy/ti/phy-j721e-wiz.c

## Purpose
This file implements the TI J721E/J7200/AM64/J784S4/J721S2 WIZ wrapper driver for Cadence SERDES blocks. It configures WIZ wrapper registers, exposes reset controls for the whole SERDES and lanes, registers reference-clock mux/divider/gate outputs, handles Type-C lane swapping, and instantiates the child SERDES platform device.

## Important APIs and Data Structures
`struct wiz` is the main context: local and optional SCM regmaps, regmap fields for reset/clock/lane controls, lane PHY types, Type-C GPIO state, input/output clocks, child SERDES device, and reset-controller metadata. `struct wiz_data` captures variant-specific register fields and clock topology. `struct wiz_clk_mux`, `struct wiz_clk_divider`, and `struct wiz_phy_en_refclk` implement custom clock providers. `wiz_phy_reset_ops` provides reset-controller `.assert` and `.deassert` for reset id 0 and per-lane ids.

## Control Flow
Probe obtains the `serdes` child node, maps its register resource, creates a regmap, optionally looks up `ti,scm`, reads `num-lanes`, validates Type-C direction debounce configuration, derives lane protocol types from child `phy` or `link` nodes, initializes all regmap fields, enables SCM override if present, registers reset controls, enables runtime PM, initializes clock providers, and runs `wiz_init()` unless hardware already has enabled lanes. It then creates the child SERDES platform device. WIZ init performs POR reset, per-lane mode selection, SGMII/QSGMII/USXGMII MAC divider setup, and raw-interface enablement. Reset deassert id 0 handles Type-C swap before lifting `phy_reset_n`; lane reset deassert configures full-rate divider and forces/enables the lane.

## Dependencies
The driver depends on generic reset-controller support, clock provider APIs, regmap/regmap-field, syscon, GPIO descriptors, OF platform child creation, runtime PM, mux-related PHY DT bindings, and `dt-bindings/phy/phy-ti.h` output clock indexes.

## Integration Points
Consumers use this node as a reset provider and clock provider, while the child `serdes` node becomes the actual SERDES PHY device. Variant compatibles select 16G or 10G clock/register layouts. Type-C orientation integrates through an optional `typec-dir` GPIO or through master-lane metadata for USB3 lanes. SCM syscon is required for J7200 WIZ 10G supplemental control fields.

## Risks
The wrapper and child SERDES share sequencing assumptions: clocks and resets must be registered before child creation. Lane type derivation relies on child node `reg`, `cdns,num-lanes`, and `cdns,phy-type`; invalid ranges could overwrite lane arrays if DT is wrong. Clock cleanup differs by variant and must match registration style. Type-C debounce values outside 100-1000 ms fail probe. Resume reinitializes WIZ and clock fields, so incomplete saved mux state can disturb consumers.

## Test and Build Signals
Build coverage requires TI WIZ support, reset-controller, clock provider, GPIO, regmap, and OF platform APIs. Probe-time signals include successful clock provider registration, reset-controller registration, and child SERDES creation. Runtime validation includes correct lane resets for PCIe/USB3/DP/SGMII/QSGMII/USXGMII, Type-C lane swap behavior, stable clock parent/divider operation, and noirq suspend/resume restoring mux and WIZ state.
