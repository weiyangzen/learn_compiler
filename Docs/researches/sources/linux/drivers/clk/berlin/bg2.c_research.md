# Research: sources/linux/drivers/clk/berlin/bg2.c

## Purpose
Builds the Berlin2/BG2/BG2CD clock tree by combining PLL helpers, AVPLL helpers, divider cells, gate cells, fixed-factor clocks, and a onecell provider. This is the SoC integration layer for the Berlin common helpers.

## Important APIs/Data Structures
- Register-offset constants covering global registers, PLLs, AVPLLs, muxes, and per-device clock controls.
- Name/ID tables `clk_names[]`, `bg2_pll_map`, `default_parent_ids[]`, `bg2_divs[]`, and `bg2_gates[]`.
- Global state `clk_data`, `lock`, and `gbase`.
- Init hook `berlin2_clock_setup()` and `CLK_OF_DECLARE`.

## Control Flow
At early DT init, `berlin2_clock_setup()` allocates onecell storage, maps the parent global-register block, optionally overrides reference/video clock names from DT, registers sys/mem/cpu PLLs, registers two AVPLL VCOs plus sixteen AVPLL channels, creates several intermediate muxes and bypass switches, then iterates divider and gate tables to register leaf clocks. It finally adds `twd` as a fixed `cpu/3` clock, checks the onecell array for registration failures, and publishes an `of_clk_hw_onecell` provider.

## Dependencies
- Uses `dt-bindings/clock/berlin2.h`.
- Consumes `berlin2-avpll`, `berlin2-div`, `berlin2-pll`, and `common.h`.
- Requires the Berlin helper objects to be linked in by the local Makefile.

## Integration Points
- Compatible string `marvell,berlin2-clk`.
- Encodes SoC-specific mux topology, AVPLL quirks, and gate indices.
- Feeds consumers by numeric clock IDs through the onecell provider.

## Risks
- The file contains explicit comments about unknown audio/video PLL pieces and assumptions about parentage, so parts of the tree are knowingly approximate.
- Registration uses many unmanaged helper allocations with no successful-path teardown.
- `clk_names[]` is mutated after registering bypass muxes, so later users rely on post-registration names rather than original identifiers.

## Test/Build Signals
- Build signal is `bg2.o` being linked for both `CONFIG_MACH_BERLIN_BG2` and `CONFIG_MACH_BERLIN_BG2CD`.
- Runtime errors are reported during leaf registration scanning.
- No dedicated tests exist.
