# Research: sources/linux/drivers/clk/bcm/clk-bcm2835.c

## Purpose
This is the main CPRMAN clock driver for BCM2835 and BCM2711-class SoCs. It models the full clock manager hierarchy, including PLLs, PLL channel dividers, consumer-facing CM clocks, a few simple gates, and the SoC-specific differences between BCM2835 and BCM2711.

## Important APIs/data structures
- `struct bcm2835_cprman`: top-level driver state containing MMIO registers, lock, parent-name resolution, SoC type, and onecell clock storage.
- Descriptor structures `bcm2835_pll_data`, `bcm2835_pll_divider_data`, `bcm2835_clock_data`, and `bcm2835_gate_data`.
- Runtime clock-private structures `bcm2835_pll`, `bcm2835_pll_divider`, and `bcm2835_clock`.
- Ops tables `bcm2835_pll_clk_ops`, `bcm2835_pll_divider_clk_ops`, `bcm2835_clock_clk_ops`, and `bcm2835_vpu_clock_clk_ops`.
- `clk_desc_array[]`: the central descriptor table that enumerates every PLL, divider, CM clock, and gate the driver can register.
- `bcm2835_clk_probe()`: the probe sequence that instantiates the clock tree.

## Control flow
Probe maps CPRMAN registers, resolves actual DT parent names into `real_parent_names`, allocates a onecell clock provider, and iterates `clk_desc_array[]` to register every descriptor supported by the current SoC. The registration helpers specialize by clock type: PLLs expose prepare, unprepare, rate calculation, rate selection, and analog-programming logic; PLL dividers toggle hold or load bits around channel divider changes; CM clocks implement parent selection, fixed-point divider programming, rate determination, and optional parent-rate propagation; simple gates wrap a single gate bit. After registration the driver permanently prepares the SDRAM clock's parent to satisfy firmware assumptions, then publishes the whole provider through `of_clk_add_hw_provider()`.

## Dependencies
- Common clock framework, debugfs support, platform-driver infrastructure, and DT parent resolution.
- BCM2835 binding indices from `dt-bindings/clock/bcm2835.h`.
- MMIO access to both CM_* and A2W_* register blocks.
- Firmware behavior assumptions, especially around PLLC instability under firmware control and the SDRAM-parent recalibration loop.

## Integration points
- Serves both `brcm,bcm2835-cprman` and `brcm,bcm2711-cprman`, with descriptor filtering through the `supported` bitmask.
- Supplies the foundational PLL and derived clock tree used by GPU/VPU, storage, display, PCM/PWM, UART, and other subsystems.
- Integrates with DT-assigned clock parents by resolving canonical internal parent names like `xosc`, `plld_per`, or `pllh_aux` to actual upstream provider names.
- Exposes debugfs register views for PLLs and CM clocks to aid bring-up and troubleshooting.

## Risks
- The driver mixes rate programming, analog PLL sequencing, lock polling, firmware workarounds, and SoC-family conditionals in one large table-driven implementation, so regressions can be broad.
- Firmware can retune PLLC-derived parents asynchronously on some systems, which is why the code avoids selecting them unless they were already active.
- Several clocks are marked critical or treated specially because disabling or reparenting them can break firmware, SDRAM recalibration, or core interconnects.
- Fixed-point divider handling, low-jitter heuristics, and parent-propagation paths are subtle and easy to mis-handle for new clocks.

## Test/build signals
- Build signal: successful compilation validates the large descriptor table, common-clock ops, and BCM2835/BCM2711 conditionals.
- Probe signal: the onecell provider should register a large clock set whose membership changes correctly by SoC type.
- Functional signal: consumers should be able to reparent and retune supported clocks, PLL lock polling should succeed, and critical firmware-sensitive paths such as SDRAM and VPU clocks should remain stable.
- Debug signal: debugfs register sets and optional measurement hooks provide additional validation during bring-up.
