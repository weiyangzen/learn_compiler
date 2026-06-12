# Research: sources/linux/drivers/clk/sunxi-ng/ccu-sun8i-de2.h

## Purpose
This header defines the internal/exported clock numbering used by the DE2/DE3/DE33 display-engine CCU driver. It mainly identifies intermediary divider clocks that are present in the provider's tables even though some are not part of the public binding surface.

## Important APIs/Data Structures
- Divider index macros `CLK_MIXER0_DIV`, `CLK_MIXER1_DIV`, `CLK_WB_DIV`, and `CLK_ROT_DIV`.
- `CLK_NUMBER_WITH_ROT` and `CLK_NUMBER_WITHOUT_ROT` let the C file size variant-specific onecell tables based on whether the hardware includes a rotation block.
- Included DT binding headers provide the public clock and reset IDs for DE2 consumers.

## Control Flow
- No runtime control flow exists.
- At compile time, the implementation file uses these constants to size and populate the multiple variant-specific `clk_hw_onecell_data` tables.

## Dependencies
- `dt-bindings/clock/sun8i-de2.h`
- `dt-bindings/reset/sun8i-de2.h`
- `ccu-sun8i-de2.c`

## Integration Points
- Bridges the DE2 driver's exported tables to the DT binding ABI.
- Captures the difference between variants with and without rotation hardware so the provider does not over-advertise clocks.

## Risks
- Because the driver has several variant-specific hardware tables, any mistake in these sizing constants could truncate or overrun the exported index space for one variant.
- The comment that intermediary dividers are not exported publicly means maintainers must be careful about which IDs are internal-only versus ABI-visible.

## Test/Build Signals
- Build success depends on these constants matching the variant-specific onecell table population in `ccu-sun8i-de2.c`.
- Runtime validation is that clients see the correct number of clocks for a rotation-capable or rotation-less DE instance.

