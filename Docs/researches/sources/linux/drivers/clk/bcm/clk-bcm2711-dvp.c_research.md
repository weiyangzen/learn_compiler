# Research: sources/linux/drivers/clk/bcm/clk-bcm2711-dvp.c

## Purpose
This driver exposes the BCM2711 DVP block's small clock and reset surface. It registers two HDMI-related gate clocks and a six-line simple reset controller from the same MMIO region.

## Important APIs/data structures
- `struct clk_dvp`: owns the onecell clock data and embedded `reset_simple_data` controller.
- `clk_dvp_parent`: parent-data descriptor referencing clock index 0 from DT.
- `clk_dvp_probe()`: the platform-driver setup path.
- Gate-clock registration through `clk_hw_register_gate_parent_data()` and reset-controller registration through `devm_reset_controller_register()`.

## Control flow
Probe allocates the driver state and onecell container, maps the MMIO resource, initializes the embedded simple reset controller, and registers it. It then creates `hdmi0-108MHz` and `hdmi1-108MHz` gate clocks backed by bits in `DVP_HT_RPI_MISC_CONFIG`, publishes them through `of_clk_add_hw_provider()`, and unwinds registrations on failure. Removal unregisters both gate clocks.

## Dependencies
- Common clock framework gate helpers.
- Generic simple-reset support from `reset-simple.h`.
- Platform-driver MMIO resource mapping and DT matching for `brcm,brcm2711-dvp`.

## Integration points
- Couples clock gating and reset control for the DVP block in one driver because both live in the same register block.
- Uses parent-data indexing instead of a hard-coded parent name, making the DT clock order part of the ABI.
- Exports a onecell clock provider and a reset controller from the same node.

## Risks
- The reset and clock gates share one spinlock and one register region, so wrong bit assignments can cross-impact resets and clock enables.
- The provider is added with `of_clk_add_hw_provider()` but the remove path only unregisters the gates, so the implementation assumes a non-hotpluggable lifetime.
- The driver exports only two clocks even though the register space also houses resets, so consumers must use the correct subsystem for each control.

## Test/build signals
- Build signal: successful compilation requires both reset-controller and common-clock APIs selected by Kconfig.
- Probe signal: the node should publish two clock outputs and six resets when the MMIO resource is valid.
- Functional signal: enabling or disabling the HDMI clocks should toggle the expected bits without interfering with reset status.
