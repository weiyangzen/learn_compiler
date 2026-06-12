# Research: sources/linux/drivers/clk/clk-npcm7xx.c

## Purpose
Implements a read-mostly clock generator provider for Nuvoton NPCM7xx hardware. The driver assumes boot firmware has already configured the clock tree and mainly exposes the resulting PLL, mux, divider, and fixed-factor clocks to DT consumers.

## Important APIs/data structures
- `struct npcm7xx_clk_pll`: custom read-only PLL object.
- Declarative tables:
  `npcm7xx_plls[]`, `npcm7xx_muxes[]`, and `npcm7xx_divs[]`.
- `npcm7xx_clk_pll_ops`: only `.recalc_rate`.
- Provider-wide spinlock `npcm7xx_clk_lock`.

## Control flow
- `npcm7xx_clk_init()` runs from `CLK_OF_DECLARE`.
  It resolves the MMIO resource, maps the register space, allocates a onecell array, and initializes all slots to `-EPROBE_DEFER`.
- It registers PLL clocks first using `npcm7xx_clk_register_pll()`, which allocates a custom object and computes rate from the PLLCON fields.
- Then it registers fixed `/2` factors for PLL1 and PLL2.
- Next it registers muxes from `npcm7xx_muxes[]` using `clk_hw_register_mux_table()` against the shared `CLKSEL` register.
- Finally it registers dividers from `npcm7xx_divs[]` using `clk_hw_register_divider()`.
- Once all clocks exist, it publishes the onecell provider with `of_clk_add_hw_provider()`.

## Dependencies
- Common clock framework.
- MMIO access and bitfield helpers.
- DT bindings for NPCM7xx clock IDs.
- Early DT `CLK_OF_DECLARE` registration.

## Integration points
- Consumers use a single OF provider node for all logical clocks.
- Most clocks are built from stock CCF fixed-factor, mux, and divider helpers; only PLLs require custom rate decoding.
- The driver comments explicitly state bootloader ownership of hardware setup, so runtime policy is intentionally limited.

## Risks
- The file only models current hardware state; there are no set-rate or gate operations, so consumers cannot repair bad firmware configuration through CCF.
- PLL rate computation guards against zero parent rate, but other bad register encodings are largely trusted.
- Early-init error paths manually free/unmap resources and must remain aligned with registration order.

## Test/build signals
- Registered exclusively through `CLK_OF_DECLARE` for the `nuvoton,npcm750-clk` compatible.
- No local tests; reliability comes from a read-only design and heavy reuse of standard CCF helpers.
