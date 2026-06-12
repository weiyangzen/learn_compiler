# Research: sources/linux/drivers/clk/renesas/r8a7796-cpg-mssr.c

## Purpose
- Describes the Gen3 `r8a7796` clock and MSSR topology, covering both the main M3-W configuration and an M3-W+ compatibility fixup.
- Supplies the common Renesas clock code with the core clocks, module clocks, critical modules, and mode-pin PLL table for this SoC family.

## Important APIs/Data Structures
- `r8a7796_core_clks[]` mirrors the rich Gen3 tree around PLL0-PLL4, S0-S3 buses, SDHI, RPC, serial/audio clocks, and the `r` path.
- `r8a7796_mod_clks[]` is mutable `__initdata`, allowing probe-time fixups to remove invalid module clocks.
- `r8a7796_crit_mod_clks[]` marks the critical modules.
- `r8a77961_mod_nullify[]` is a fixup list that names module IDs absent on the `r8a77961` variant.
- `cpg_pll_configs[]` and `r8a7796_cpg_mssr_info` provide the usual Gen3 PLL/configuration metadata.

## Control Flow
- `r8a7796_cpg_mssr_init()` reads mode pins, decodes them through the 16-entry PLL table, and rejects prohibited strap combinations.
- Before generic CPG initialization, it checks the device node compatibility for `"renesas,r8a77961-cpg-mssr"`.
- On that compatible, it calls `mssr_mod_nullify()` to erase specific module clocks from `r8a7796_mod_clks[]`, preventing registration of hardware absent on the cut-down variant.
- It then delegates to `rcar_gen3_cpg_init()`, after which generic registration consumes the possibly modified metadata.

## Dependencies
- Requires `linux/of.h` because variant handling is driven by the bound compatible string.
- Uses `renesas-cpg-mssr.h`, `rcar-gen3-cpg.h`, `rcar-rst.h`, and `dt-bindings/clock/r8a7796-cpg-mssr.h`.

## Integration Points
- Serves both `r8a7796` and `r8a77961`-style compatibles through one implementation plus probe-time module nullification.
- The `mssr_mod_nullify()` call is a direct integration point with the shared MSSR framework's notion of absent hardware.
- DTS consumers and downstream peripheral drivers depend on the post-fixup clock inventory being accurate for the actual chip.

## Risks
- Mutable module tables are easy to misuse; a bad nullification list can either hide valid hardware or expose nonexistent modules.
- Variant-specific behavior is driven by compatible strings, so DT mismatches can produce incorrect clock inventories even if the code is correct.
- As with other Gen3 drivers, PLL strap mistakes have system-wide frequency impact.

## Test/Build Signals
- Must compile with OF support and the shared Gen3/MSSR helper APIs.
- Runtime validation should include both `r8a7796` and `r8a77961` compatibles, checking that nullified modules disappear only on the latter.
- Additional signals are normal clock-provider registration and successful bring-up of storage, media, and serial peripherals.
