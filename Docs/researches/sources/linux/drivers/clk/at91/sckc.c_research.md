# Research: sources/linux/drivers/clk/at91/sckc.c

## Purpose
`sckc.c` implements AT91 slow-clock controller support. It registers low-speed RC oscillators, crystal oscillators, and the final slow-clock mux for several AT91 and Microchip SoC families, handling both legacy DT layouts and newer onecell providers.

## Important APIs/data structures
- `struct clk_slow_bits`: per-SoC bit definitions for enable, bypass, and source-selection control.
- Clock-private structs `clk_slow_osc`, `clk_sama5d4_slow_osc`, `clk_slow_rc_osc`, and `clk_sam9x5_slow`.
- Clock ops tables `slow_osc_ops`, `slow_rc_osc_ops`, `sam9x5_slow_ops`, and `sama5d4_slow_osc_ops`.
- Registration helpers `at91_clk_register_slow_osc()`, `at91_clk_register_slow_rc_osc()`, and `at91_clk_register_sam9x5_slow()`.
- SoC setup entry points registered through `CLK_OF_DECLARE()`, including `of_at91sam9x5_sckc_setup()`, `of_sam9x60_sckc_setup()`, and `of_sama5d4_sckc_setup()`.

## Control flow
The low-level clock ops manipulate the SCKC control register to enable or disable the crystal or RC source, report preparation state, and switch the mux parent with the required guard delay. Family-specific setup functions map the SCKC registers, resolve the crystal parent from DT, create the fixed or controllable RC and crystal clocks, then register either a single `slowck` output or the `md_slck` plus `td_slck` split used on newer SoCs. There is explicit backward-compatibility logic for old child-node DT layouts on AT91SAM9x5-class hardware, and each setup routine publishes the resulting provider through either simple or onecell clock-provider helpers.

## Dependencies
- Common clock framework and `clk_hw` registration APIs.
- MMIO access via `of_iomap()`, `readl()`, and `writel()`.
- DT parent lookup helpers and optional legacy child-node lookups.
- `dt-bindings/clock/at91.h` for onecell indices like `SCKC_MD_SLCK` and `SCKC_TD_SLCK`.

## Integration points
- Supplies foundational slow-clock sources that PMC drivers such as SAMA5D3, SAMA5D4, SAMA7G5, and SAMA7D65 rely on.
- Handles SoC-specific timing and control semantics through per-family `clk_slow_bits` descriptions.
- Preserves compatibility with both modern and older device-tree bindings.

## Risks
- The prepare and parent-switch paths rely on precise microsecond delays; shortening them risks unstable oscillators or glitchy parent transitions.
- Different SoC families interpret the control register differently, so the `clk_slow_bits` mapping must remain exact.
- Legacy DT compatibility increases branching complexity and makes silent misconfiguration possible if parent names are missing.

## Test/build signals
- Build signal: successful compilation proves the various `clk_hw` registration variants and binding indices still match the common clock APIs.
- Boot signal: PMC drivers should be able to resolve `slowck`, `md_slck`, and `td_slck` providers during early initialization.
- Functional signal: boards should switch between RC and crystal slow-clock sources without hangs, and fixed-rate outputs should report the expected 32.768 kHz characteristics.
