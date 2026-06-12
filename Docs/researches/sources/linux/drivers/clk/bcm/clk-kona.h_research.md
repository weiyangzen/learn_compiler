# Research: sources/linux/drivers/clk/bcm/clk-kona.h

## Purpose
Defines the metadata model for Broadcom Kona CCUs and clocks. The header describes policies, gates, dividers, selectors, triggers, per-clock payloads, CCU state, and convenience macros used by both setup and runtime code.

## Important APIs/Data Structures
- Core structs: `bcm_clk_policy`, `bcm_clk_gate`, `bcm_clk_hyst`, `bcm_clk_div`, `bcm_clk_sel`, `bcm_clk_trig`, `peri_clk_data`, `kona_clk`, `ccu_policy`, and `ccu_data`.
- Flag macros and state predicates such as `gate_exists()`, `divider_exists()`, `selector_exists()`, and `trigger_exists()`.
- Construction macros: `POLICY`, `HW_SW_GATE`, `DIVIDER`, `FRAC_DIVIDER`, `SELECTOR`, `TRIGGER`, `CLOCKS`, `KONA_CLK`, and `KONA_CCU_COMMON`.
- Exported symbols: `kona_peri_clk_ops`, `scaled_div_max()`, `kona_dt_ccu_setup()`, and `kona_ccu_init()`.

## Control Flow
The header itself has no runtime path, but it defines the data and macros that drive all Kona control flow. Setup code allocates parent selector tables into `bcm_clk_sel`, runtime code stores cached scaled divider values in `bcm_clk_div.u.s.scaled_div`, and CCU-wide init logic walks the flexible-array `ccu_data.kona_clks[]`.

## Dependencies
- Standard kernel, DT, allocation, spinlock, and CCF headers.
- Consumed directly by `clk-kona.c`, `clk-kona-setup.c`, and any SoC-specific Kona CCU table file.

## Integration Points
- Encodes the stable ABI between static SoC description data and generic Kona clock code.
- Its macros embed the convention that DT parent arrays may contain `BAD_CLK_NAME` placeholders and that hardware selector values are derived from original parent-list positions.

## Risks
- Many macros assume correct field widths and offsets; misuse is easy because the types are plain structs.
- `PARENT_COUNT_MAX` and `u8`-sized parent indexes constrain parent fanout.
- Flexible-array patterns (`clocks[]`, `kona_clks[]`) require careful allocation by callers.

## Test/Build Signals
- Compile-time centrality is the primary signal: nearly every Kona source in this area depends on these declarations.
- No embedded tests or assertions beyond macros and shared constants.
