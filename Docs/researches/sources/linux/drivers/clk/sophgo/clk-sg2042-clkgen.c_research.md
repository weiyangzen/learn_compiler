# Research: sources/linux/drivers/clk/sophgo/clk-sg2042-clkgen.c

## Purpose
Implements the SG2042 clock-generator driver, which builds a multi-level tree of gate, divider, and mux clocks downstream of the SG2042 PLL block.

## Important APIs/Data Structures
- Custom clock wrappers:
  - `struct sg2042_divider_clock`
  - `struct sg2042_gate_clock`
  - `struct sg2042_mux_clock`
- Registration helpers:
  - `sg2042_clk_register_divs()`
  - `sg2042_clk_register_gates_fw()`
  - `sg2042_clk_register_gates()`
  - `sg2042_clk_register_muxs()`
- Runtime ops and helpers:
  - `sg2042_clk_divider_recalc_rate()`
  - `sg2042_clk_divider_determine_rate()`
  - `sg2042_clk_divider_set_rate()`
  - `sg2042_mux_notifier_cb()`
- Large static descriptor arrays encode two-level clock topology, parent aliases, and mux tables.

## Control Flow
The file first defines level-1 clocks sourced directly from PLL outputs, then level-2 clocks sourced from level-1 muxes/dividers. Probe allocates `sg2042_clk_data`, maps registers, and registers clocks in strict dependency order: firmware-parent gates, level-1 dividers, muxes, level-2 dividers, then level-2 gates. Registration updates placeholder parent pointers as each upstream clock becomes available. Mutable muxes register a notifier that temporarily switches them to the FPLL input before a rate change and restores the original parent afterward.

## Dependencies
- Device-tree IDs from `dt-bindings/clock/sophgo,sg2042-clkgen.h`.
- Shared provider container from `clk-sg2042.h`.
- SG2042 PLL clocks must already exist; many firmware parents are named `mpll`, `fpll`, `dpll0`, and `dpll1`.
- Uses standard CCF divider/mux/gate helpers plus MMIO and spinlocks.

## Integration Points
- Binds to `compatible = "sophgo,sg2042-clkgen"`.
- Publishes the main SG2042 peripheral/system clock tree to consumers.
- Sits between the PLL provider and the RP gate provider in the overall SG2042 clock stack.

## Risks
- Registration ordering is critical because many parent arrays are patched in-place as upstream clocks are created.
- The file documents at least one known hardware-model gap: missing fixed 1/2 divider information for PCIe-related paths means some reported rates are intentionally wrong.
- Multiple comments and `FIXME` notes indicate reliance on hardware defaults, especially around mux initial parent selection.

## Test/Build Signals
- Build signal: separate platform driver gated by `CONFIG_CLK_SOPHGO_SG2042_CLKGEN`.
- Runtime signals: registration failures log clock names; notifiers add extra dynamic behavior during parent rate changes.
- No self-tests are present; validation is probe success, provider export, and correct downstream rates on SG2042 systems or compile-test coverage.
