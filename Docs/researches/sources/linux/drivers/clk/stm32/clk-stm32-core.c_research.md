# Research: sources/linux/drivers/clk/stm32/clk-stm32-core.c

## Purpose
This file is the shared Common Clock Framework implementation for newer STM32 RCC drivers. It initializes reset and clock providers from SoC-specific `stm32_rcc_match_data`, and supplies reusable `clk_ops` plus registration helpers for STM32 mux, gate, divider, and composite clocks.

## Important APIs/data structures
- `stm32_rcc_init(struct device *dev, const struct of_device_id *match_data, void __iomem *base)`: top-level entry used by STM32MP13/21/25 platform drivers.
- `stm32_rcc_clock_init(...)`: allocates `struct clk_hw_onecell_data`, iterates `tab_clocks`, applies the optional security filter, registers each hardware clock, and publishes the provider through `devm_of_clk_add_hw_provider`.
- `struct stm32_rcc_match_data`: SoC contract from `clk-stm32-core.h` carrying `tab_clocks`, `clock_data`, `reset_data`, and optional `check_security` / `multi_mux`.
- `struct clk_stm32_clock_data`: runtime register description bundle containing gate, mux, divider tables and a gate reference-count array.
- `clk_stm32_mux_ops`, `clk_stm32_gate_ops`, `clk_stm32_divider_ops`, `clk_stm32_composite_ops`: reusable `clk_ops` instances exported to SoC files.
- Register helpers `clk_stm32_mux_register`, `clk_stm32_gate_register`, `clk_stm32_div_register`, and `clk_stm32_composite_register`: attach common runtime fields (`base`, `lock`, `clock_data`) before `devm_clk_hw_register`.

## Control flow
`stm32_rcc_init` first resolves the matching `of_device_id`, then initializes resets via `stm32_rcc_reset_init`, then clocks via `stm32_rcc_clock_init`. Clock init allocates a onecell array sized by `maxbinding`, seeds all entries with `ERR_PTR(-ENOENT)`, and walks every `clock_config`. Each entry may be skipped if `check_security()` denies access. Otherwise its `func` pointer creates or registers the clock. Successful clocks are stored by binding id unless the config uses `NO_ID`.

At runtime, the reusable ops map CCF callbacks onto raw RCC register accesses. Mux callbacks read and update bitfields defined by `stm32_mux_cfg`. Gate callbacks implement reference-counted enable/disable via `gate_cpt[]`, so multiple logical consumers sharing one bit only clear the hardware gate when the counter drops to zero. Divider and composite callbacks compute rates from divider tables and flags, and write back new divider encodings under the shared spinlock.

Composite clocks add two extra behaviors. `clk_stm32_composite_set_parent` can reparent a sibling clock when the SoC supplies `is_multi_mux`, keeping shared selector consumers coherent. Safe mux handling uses the `MUX_SAFE` flag: disabling a composite can move its mux to safe parent index 0 when the clock is unused, and re-enable restores the previously selected parent.

## Dependencies
- Linux CCF types and helpers from `<linux/clk-provider.h>` transitively via the header, plus `divider_get_val`, `divider_determine_rate`, `divider_ro_determine_rate`, and `__clk_mux_determine_rate`.
- MMIO helpers `readl`/`writel`, `DIV_ROUND_UP_ULL`, and spinlock primitives.
- `reset-stm32.h` for reset-provider registration.
- SoC-specific register topology supplied entirely by `stm32_rcc_match_data` and nested tables from companion drivers.

## Integration points
- Called directly by `clk-stm32mp13.c`, `clk-stm32mp21.c`, and `clk-stm32mp25.c` probe paths.
- Consumes the `clock_config` arrays built in SoC drivers through `STM32_*_CFG` macros from the header.
- Interacts with reset infrastructure by chaining into `stm32_rcc_reset_init` before clock registration.
- Exports reusable ops and registration helpers used to build static `struct clk_stm32_*` objects in SoC-specific files.

## Risks
- Gate reference counting assumes all shared gate users route through this driver; external hardware manipulation or mismatched clock definitions can desynchronize `gate_cpt[]` from register state.
- `stm32_rcc_clock_init` aborts on the first registration failure, so one broken clock description prevents provider registration for the whole RCC block.
- Safe mux restoration depends on the CCF parent index still matching the intended hardware selector; unexpected out-of-band selector writes could restore the wrong source.
- `BIT(mux->width) - 1` assumes widths are valid and small; malformed SoC tables would corrupt selector masking.

## Test/build signals
- Build signal is strong through direct dependence on exported `clk_ops` and registration symbols from SoC drivers; type drift in `clock_config`, `stm32_rcc_match_data`, or `clk_stm32_*` structs will fail compilation quickly.
- Runtime smoke path is platform probe on MP13/MP21/MP25: successful `devm_of_clk_add_hw_provider` registration and functional consumer clock enables exercise this file.
- Shared-gate and safe-mux behavior are only indirectly exercised through peripheral drivers requesting those clocks; no self-tests are present here.
