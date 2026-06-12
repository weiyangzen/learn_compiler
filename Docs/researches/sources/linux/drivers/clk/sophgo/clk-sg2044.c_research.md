# Research: sources/linux/drivers/clk/sophgo/clk-sg2044.c

## Purpose
Implements the main SG2044 common clock controller: dividers, muxes, and gates built on top of the separate SG2044 PLL provider.

## Important APIs/Data Structures
- Custom wrappers:
  - `struct sg2044_div`
  - `struct sg2044_mux`
  - `struct sg2044_gate`
  - shared `struct sg2044_clk_common`
- Provider state:
  - `struct sg2044_clk_ctrl`
  - `struct sg2044_clk_desc_data`
- Key helpers and ops:
  - `_sg2044_div_recalc_rate()`, `_sg2044_div_determine_rate()`, `sg2044_div_set_reg_div()`
  - `sg2044_mux_notifier_cb()`
  - `sg2044_clk_fix_init_parent()`
  - `sg2044_clk_init_ctrl()` and `sg2044_clk_probe()`
- Large static arrays `sg2044_div_commons`, `sg2044_mux_commons`, and `sg2044_gate_commons` define the clock inventory.

## Control Flow
The file is heavily declarative. Static macros create every divider, mux, and gate object with either firmware-parent data or parent `clk_hw` pointers. Probe maps the controller MMIO region, reads descriptor data from OF match data, allocates the onecell provider, and registers clocks in dependency order: all dividers first, then muxes, then gates. Muxes may install a notifier that temporarily switches to parent 0 during parent rate changes and restores the saved parent afterward. Gate registration calls `sg2044_clk_fix_init_parent()` to translate static parent placeholders into the actual registered `clk_hw` pointers from the onecell array.

## Dependencies
- Depends on the SG2044 PLL provider by firmware parent name (`fpll0`, `mpll0`, `dpll0`, etc.).
- Uses standard CCF gate/mux/divider helpers, MMIO access, spinlocks, and notifier support.
- Consumes DT binding IDs from `sophgo,sg2044-clk.h`.

## Integration Points
- Binds to `compatible = "sophgo,sg2044-clk"`.
- Exports the non-PLL SG2044 clock tree to all peripheral consumers.
- Complements `clk-sg2044-pll.c`; both drivers are required for the full SG2044 clock topology.

## Risks
- Registration order is critical because many gate parents are other registered clocks resolved by ID after the fact.
- The file is very large and table-driven, which makes copy/paste errors plausible; the current snapshot visibly contains duplicated tokens and repeated lines, reinforcing that risk.
- Divider and mux notifiers intentionally manipulate parent selection during rate changes; if a consumer assumes uninterrupted source identity, that transition can be surprising.

## Test/Build Signals
- Build signal: standalone platform driver under `CONFIG_CLK_SOPHGO_SG2044`.
- Runtime signals: `dev_err_probe()` on missing match data and notifier-registration errors.
- No self-tests exist; validation comes from successful probe, correct provider population, and believable rate/parent behavior on SG2044 systems or through compile coverage.
