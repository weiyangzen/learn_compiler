# Research: sources/linux/drivers/clk/ti/adpll.c

## Purpose
This file implements the DM814x ADPLL driver using the common clock framework. It exposes the DCO clock and its derived mux/divider/gate/fixed-factor children for both ADPLL-S and ADPLL-LJ hardware variants.

## Important APIs/Data Structures
- `struct ti_adpll_data` owns MMIO bases, parent clocks, the internal clock registry, onecell outputs, and a spinlock for shared register access.
- `struct ti_adpll_platform_data` differentiates type-S and type-LJ instances.
- Internal child-clock setup helpers:
  - `ti_adpll_init_dco()`
  - `ti_adpll_init_divider()`
  - `ti_adpll_init_mux()`
  - `ti_adpll_init_gate()`
  - `ti_adpll_init_fixed_factor()`
  - `ti_adpll_init_clkout()`
- DCO runtime ops are provided by `ti_adpll_ops`; output mux/gate behavior is synthesized per-output.

## Control Flow
Probe flow:
1. `ti_adpll_probe()` allocates `ti_adpll_data`, maps registers, unlocks shared PLLSS registers for type-S, and resolves input clocks from DT.
2. It allocates the internal clock table, registers the DCO clock, then creates child clocks depending on the platform type.
3. Finally it publishes the output onecell provider with `of_clk_add_provider()`.

Runtime flow:
- `ti_adpll_prepare()` clears idle bypass and waits for lock; `unprepare()` restores bypass.
- `ti_adpll_recalc_rate()` reads `MN2DIV`, `M2NDIV`, and `FRACDIV` to derive DCO frequency, applying type-S multipliers when `REGM4XEN` is set.
- Output clocks such as `clkout`, `clkoutx2`, `clkouthif`, `clkdcoldo`, and `clkoutldo` are built from muxes, dividers, gates, and fixed factors around the DCO and bypass sources.

## Dependencies
- Common clock framework, `clkdev`, and onecell providers.
- DT matching via `ti_adpll_match`.
- Raw MMIO access plus register-level lock sequencing specific to TI814x ADPLL blocks.

## Integration Points
- Compatible strings:
  - `ti,dm814-adpll-s-clock`
  - `ti,dm814-adpll-lj-clock`
- Creates `clkdev` aliases using synthesized `con_id` values derived from the physical address and output names, which lets legacy users look clocks up by short connection IDs.
- Shares its output clocks with the rest of the TI clock tree through OF provider registration.

## Risks
- Register semantics differ between ADPLL-S and ADPLL-LJ, but much of the code path is shared; incorrect platform data would produce subtle output-topology bugs.
- `ti_adpll_prepare()` ignores the return value of `ti_adpll_wait_lock()` and always returns `0`, so lock failures are logged but not surfaced to the caller.
- Alias generation truncates to `ADPLL_MAX_CON_ID`; long output names can degrade legacy lookup behavior.
- The driver manually manages child unregistration for partially failed probe paths, which is easy to regress if new clock types are added.

## Test/Build Signals
- Built under `CONFIG_COMMON_CLK_TI_ADPLL`; successful compilation on `COMPILE_TEST` is useful because the file has many framework touchpoints.
- Runtime signals are correct input-clock resolution, successful provider registration, and ADPLL lock success during prepare.
- No explicit tests exist; many bugs would first appear as missing output clocks or clocks stuck in bypass.
