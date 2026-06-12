# Research: sources/linux/drivers/clk/ingenic/jz4740-cgu.c

## Purpose
This file provides the clock-tree description for the Ingenic JZ4740 CGU. It models the SoC PLL, core bus dividers, LCD and multimedia divider chains, simple gates, and the mixed-source RTC/UDC selection logic required by the older JZ4740 clock block.

## Important APIs and data structures
- `jz4740_cgu_clocks[]` is the SoC-specific descriptor table.
- `jz4740_cgu_cpccr_div_table` and `jz4740_cgu_pll_half_div_table` encode divider field meanings.
- `pll_od_encoding[]` describes the post-divider hardware encoding for the PLL.
- `jz4740_cgu_init()` is the DT init hook that delegates to the shared CGU infrastructure and PM helper.

## Control flow
- `CLK_OF_DECLARE_DRIVER` binds `ingenic,jz4740-cgu` to `jz4740_cgu_init()`.
- The init function allocates and maps the CGU via `ingenic_cgu_new()`, registers the descriptor table through `ingenic_cgu_register_clocks()`, then enables suspend support with `ingenic_cgu_register_syscore()`.
- Clock behavior such as gating, divider programming, and mux selection is handled generically by `cgu.c` based on the metadata defined here.

## Dependencies
- Shared Ingenic CGU engine and PM helper.
- JZ4740 binding IDs from `dt-bindings/clock/ingenic,jz4740-cgu.h`.
- Linux OF clock initialization through `CLK_OF_DECLARE_DRIVER`.

## Integration points
- Exports the JZ4740 clock domain as a DT onecell provider.
- Marks CPU and DRAM-related clocks as critical to prevent accidental shutdown.
- Uses both direct gate bits (`CLKGR`) and a clear-to-gate bit in `SCR` for the UDC clock path.

## Risks
- Like the JZ4725B table, this older SoC depends on careful reverse mapping of register encodings and gate polarity.
- LCD and multimedia divider chains are simple descriptors with no extra synchronization logic, so correctness relies on hardware tolerating direct updates.
- Any mismatch between binding indices and table order would silently misidentify clocks to consumers.

## Test/build signals
- Build signal is successful compilation and DT binding alignment.
- Runtime signal is correct registration of external clocks (`ext`, `rtc`) plus functional derived clocks such as `lcd_pclk`, `mmc`, `uhc`, and `udc`.
- PM behavior is shared and should be verified by suspend/resume tests that confirm low-power-mode transitions preserve clock usability.
