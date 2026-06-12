# Research: sources/linux/drivers/clk/sunxi-ng/ccu-sun8i-h3.h

## Purpose
This header defines the clock index layout used by the shared H3/H5 CCU driver. It captures the exported PLL, bus, and module clocks and provides two different final table sizes so the implementation can expose a smaller H3 set and a larger H5 set.

## Important APIs/Data Structures
- Index macros for exported clocks such as `CLK_PLL_CPUX`, `CLK_PLL_PERIPH1`, `CLK_AHB2`, and the main bus clocks.
- `CLK_NUMBER_H3` and `CLK_NUMBER_H5` define onecell table sizes for the two supported SoC families.
- Included DT binding headers provide the public ABI for clock and reset consumers.

## Control Flow
- No runtime logic is present.
- The implementation uses these constants at compile time to populate `sun8i_h3_hw_clks` and `sun50i_h5_hw_clks`.

## Dependencies
- `dt-bindings/clock/sun8i-h3-ccu.h`
- `dt-bindings/reset/sun8i-h3-ccu.h`
- `ccu-sun8i-h3.c`

## Integration Points
- Gives the shared H3/H5 implementation a stable numbering contract for DT clients.
- The dual `CLK_NUMBER_*` values are the main integration point for handling H5-specific exports without forking the whole header.

## Risks
- The implementation must keep both onecell tables consistent with these constants; otherwise one family can regress while the other still works.
- Comments about externally exported PLLs and skipped clocks must remain accurate to avoid misleading later maintenance.

## Test/Build Signals
- Build-time confirmation comes from successful use of both `CLK_NUMBER_H3` and `CLK_NUMBER_H5` in the implementation.
- Runtime validation is that H3 and H5 providers expose the correct clock counts and index meanings for their respective DTs.

