# Research: sources/linux/include/linux/mfd/da8xx-cfgchip.h

## Purpose
This header defines register offsets and bitfields for TI DaVinci DA8xx CHIPCFG syscon registers used by multiple SoC peripheral drivers.

## Important APIs/data structures
- `CFGCHIP(n)` maps a 32-bit configuration register index to byte offset.
- CFGCHIP0 macros cover PLL0 lock and EDMA3 transfer-controller default burst sizes.
- CFGCHIP1 macros select eCAP input sources, HPI enable/byte address mode, EDMA3_1 burst size, eHRPWM TBCLK sync, and McASP0 AMUTE input source.
- CFGCHIP2 macros configure USB PHY power/reset/mode, VBUS/session sensing, clock muxes, suspend, PLL, and reference frequency.
- CFGCHIP3/4 macros cover RMII/uPP/PLL1/PRU/EMIFA clock selection and McASP AMUTE clear.

## Control flow
There is no executable code. Syscon consumers read/modify/write CHIPCFG registers using these masks to coordinate SoC-wide muxing and power/clock selections before enabling peripheral drivers.

## Dependencies
The header includes `<linux/bitops.h>` for `BIT()`. Consumers usually depend on syscon/regmap or raw MMIO access to the DA8xx chip configuration block.

## Integration points
USB PHY, EDMA, eCAP, eHRPWM, McASP, EMAC, PRU, uPP, and clock drivers use these macros to select shared SoC routing and clocking behavior.

## Risks
These registers are shared SoC control points; incorrect read-modify-write masks can disrupt unrelated peripherals. Some macros are named `CFGCHIP0_EDMA31...` in the CFGCHIP1 section, which may confuse readers even if the bit positions are intentional. Caller-side serialization is needed when multiple drivers update the same syscon register.

## Test/build signals
Build DA8xx platform drivers that include this header. Runtime signals include correct USB PHY mode/reference clock setup, eCAP source selection, EDMA burst-size programming, McASP AMUTE routing, and no regressions when multiple syscon consumers update adjacent fields.
