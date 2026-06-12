# Research: sources/linux/drivers/clk/sunxi-ng/ccu-sun50i-h6-r.h

## Purpose
This header defines the internal clock index map for the H6/H616 R_CCU driver. It captures which reduced-domain clocks are exported and sizes the onecell hardware clock array.

## Important APIs/Data Structures
- `CLK_R_AHB` and `CLK_R_APB2` are locally assigned indices for clocks not directly exported by the public binding headers.
- `CLK_NUMBER` is defined as `CLK_R_APB1_RTC + 1`, tying the internal array size to the last public binding clock.
- The included dt-binding headers provide the externally visible clock/reset IDs.

## Control Flow
- No runtime code exists here.
- The constants are consumed by `ccu-sun50i-h6-r.c` to populate the `hws[]` arrays for H6 and H616 variants.
- Comments document a design choice: most AHB/APB bus clocks are not exported except where needed for R_PIO/RTC-facing consumers.

## Dependencies
- Includes `dt-bindings/clock/sun50i-h6-r-ccu.h` and `dt-bindings/reset/sun50i-h6-r-ccu.h`.
- Depends on the implementation file to respect the declared indices and exported-range semantics.

## Integration Points
- Couples the R_CCU driver to DT clock consumer IDs.
- Helps one implementation file support two related SoCs while keeping the public numbering stable.

## Risks
- Mixed local and binding-derived numbering can be easy to misread during maintenance.
- Because `CLK_NUMBER` is derived from a public binding macro, any binding change can indirectly alter provider array sizing expectations.
- Unexported bus clocks still exist in the implementation, so the distinction between internal and public IDs must stay precise.

## Test/Build Signals
- Build correctness is largely compile-time: the `.c` file must compile and populate arrays with these indices.
- Runtime validation shows up when PRCM consumers request clock IDs and receive the intended hardware clocks.
