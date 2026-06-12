# Research: sources/linux/drivers/clk/sunxi-ng/ccu-sun6i-rtc.h

## Purpose
This header assigns local clock indices for the RTC-domain CCU implemented in `ccu-sun6i-rtc.c`. It defines the positions of internal-only clocks such as `iosc-32k` and the optional external 32 kHz gate within the exported onecell array.

## Important APIs/Data Structures
- `CLK_IOSC_32K`, `CLK_EXT_OSC32K_GATE`, `CLK_OSC24M_32K`, and `CLK_RTC_32K` enumerate RTC-domain clock IDs beyond the base DT binding values.
- `CLK_NUMBER` sizes the exported hardware clock array as `CLK_RTC_32K + 1`.
- Inclusion of `dt-bindings/clock/sun6i-rtc.h` imports the public ABI for the earlier clock IDs.

## Control Flow
- No runtime control flow exists here.
- The compile-time flow is that `ccu-sun6i-rtc.c` uses these constants to fill `sun6i_rtc_ccu_hw_clks` and expose a coherent index space to consumers.

## Dependencies
- `dt-bindings/clock/sun6i-rtc.h`
- The RTC CCU implementation file that populates the matching onecell data.

## Integration Points
- Connects the RTC CCU driver's exported hardware clocks to the binding ABI consumed by DT clients.
- Extends the binding-defined index range with internal/exported RTC support clocks not all variants necessarily register at runtime.

## Risks
- The optional external 32 kHz gate is conditionally removed in the C file; consumers must not assume every index is always backed by a registered clock.
- Index drift between this header and `sun6i_rtc_ccu_hw_clks` would cause miswired clock lookups.

## Test/Build Signals
- Build-time validation comes from successful use of these constants in the RTC CCU onecell table.
- Runtime validation is indirect: the provider should expose the expected IDs for the variant and omit the gate clock when no external source exists.

