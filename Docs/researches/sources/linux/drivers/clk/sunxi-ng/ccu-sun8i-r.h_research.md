# Research: sources/linux/drivers/clk/sunxi-ng/ccu-sun8i-r.h

## Purpose
This header defines the local clock numbering for the reduced PRCM/R CCU provider. It explicitly notes that the internal AHB0 and APB0 buses are not part of the public binding ABI even though the implementation exposes them within its internal tables.

## Important APIs/Data Structures
- `CLK_AHB0` and `CLK_APB0` define internal bus indices that are not DT-exported in the public binding.
- `CLK_NUMBER` defines the exported table size as `CLK_IR + 1`.
- Included DT binding headers provide the public clock and reset namespace for PRCM-domain consumers.

## Control Flow
- No runtime logic exists here.
- The implementation file uses these constants to size and populate its onecell export tables for A83T, H3, and A64 PRCM variants.

## Dependencies
- `dt-bindings/clock/sun8i-r-ccu.h`
- `dt-bindings/reset/sun8i-r-ccu.h`
- `ccu-sun8i-r.c`

## Integration Points
- Aligns the PRCM CCU onecell tables with the binding indices expected by client drivers.
- Encodes the distinction between internal support buses and externally meaningful peripheral clocks.

## Risks
- The note that AHB/APB bus clocks are not exported is easy to violate accidentally if later code starts treating these indices as public ABI.
- Any numbering mismatch with the variant-specific onecell tables in the C file would misroute clock requests.

## Test/Build Signals
- Build-time signal is successful compilation of the PRCM driver against these constants.
- Runtime signal is indirect: consumers should resolve the correct PRCM clocks while the internal AHB0/APB0 support indices remain implementation details.

