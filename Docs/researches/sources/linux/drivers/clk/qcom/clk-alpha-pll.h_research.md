# Research: sources/linux/drivers/clk/qcom/clk-alpha-pll.h

## Purpose
- Declares the shared type system and exported interfaces for Qualcomm alpha PLL implementations.
- Encodes the abstraction boundary between SoC-specific clock descriptions and the multi-variant implementation in `clk-alpha-pll.c`.

## Important APIs/Data Structures
- The PLL type enum identifies supported hardware families and drives register-layout and configure-function selection.
- The register-offset enum plus `clk_alpha_pll_regs` define a logical register vocabulary independent of exact address layouts.
- `struct pll_vco` describes legal VCO bands and the hardware encoding associated with each range.
- `struct clk_alpha_pll` stores register base offset, variant register layout, static config pointer, VCO table, feature flags, and the embedded `clk_regmap`.
- `struct clk_alpha_pll_postdiv` models post-divider clocks with width, shift, divider-table, and regmap-backed clock state.
- `struct alpha_pll_config` is the large configuration payload used by configure helpers to populate user/config/test/output bits.

## Control Flow
- SoC drivers fill a `struct clk_alpha_pll` or `struct clk_alpha_pll_postdiv`, point `clkr.hw.init` at the chosen CCF init data, then register it through the regmap clock helpers.
- Driver probe code chooses one of the declared configure functions, or calls `qcom_clk_alpha_pll_configure()` for type-dispatched setup.
- The selected `clk_ops` table controls whether the implementation uses direct mode sequencing, FSM-vote mode, dynamic slewing, post-divider control, or special-family behavior.

## Dependencies
- Depends on `<linux/clk-provider.h>` for `clk_hw`, `clk_ops`, and divider table definitions.
- Depends on `clk-regmap.h` because alpha PLLs are modeled as regmap-backed clocks.
- Consumers need matching implementation symbols from `clk-alpha-pll.c`.

## Integration Points
- Used by QCOM clock controller and CPU clock drivers to declare PLL instances as static data.
- The alias macros map related hardware families to shared ops or configure functions, reducing duplicate SoC code.
- Feature flags like `SUPPORTS_OFFLINE_REQ`, `SUPPORTS_FSM_MODE`, and `SUPPORTS_DYNAMIC_UPDATE` directly affect the enable and set-rate paths implemented in the `.c` file.

## Risks
- The header exposes a large and subtle configuration surface; partial initialization can compile but produce invalid hardware programming.
- The type-dispatch mechanism assumes `regs` points into `clk_alpha_pll_regs`; misuse would break `GET_PLL_TYPE()` in the implementation.
- Alias macros hide family reuse; maintainers must still ensure the reused ops actually match the target hardware semantics.

## Test/Build Signals
- Build-time health is indicated by successful compilation of drivers that statically initialize these structs and reference the exported ops.
- There are no direct tests here; effective validation comes from runtime probe and clock-tree behavior in dependent drivers.
- The density of exported declarations makes ABI consistency with `clk-alpha-pll.c` important for link success.
