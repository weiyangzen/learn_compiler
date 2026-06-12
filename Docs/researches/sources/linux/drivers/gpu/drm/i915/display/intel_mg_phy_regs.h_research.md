# Research: sources/linux/drivers/gpu/drm/i915/display/intel_mg_phy_regs.h

## Purpose
Defines MG PHY register addressing and bitfields for TC port lane/transmitter programming, DFLEX lane ownership, refclock, core clock, high-speed clock, PLL, SSC, bias, and TDC controls.

## Important APIs and Data Structures
Key macros include `MG_PHY_PORT_LN()`, `MG_TX1_LINK_PARAMS()`, `MG_TX2_LINK_PARAMS()`, `MG_TX*_PISO_READLOAD()`, `MG_TX*_SWINGCTRL()`, `MG_TX*_DRVCTRL()`, `MG_CLKHUB()`, `MG_TX*_DCC()`, `MG_DP_MODE()`, FIA/DFLEX macros, refclock/core/HS clock macros, and MG PLL register/bitfield definitions.

## Control Flow
This header is a register-definition layer; control flow is in PHY programming code that reads and writes these macros to configure lanes, clocks, PLLs, and DP mode.

## Dependencies
Depends on `intel_display_reg_defs.h` for MMIO address construction and bit helpers.

## Integration Points
Consumed by MG PHY and Type-C display code outside this file set. It is included in the listed set as a register contract for related PHY paths.

## Risks
Address construction is lane and TC-port sensitive. Incorrect lane indexing or range-pick macros can target the wrong lane or FIA block. Several bitfields are raw shifts rather than `REG_FIELD_PREP`, so callers must mask values correctly.

## Test and Build Signals
Compile all MG PHY users and test TC port bring-up, DP alt mode lane ownership, PLL lock, and signal level programming on ports 1-4.
