# Research: sources/linux/drivers/net/ethernet/intel/e1000e/phy.h

## Purpose
`phy.h` declares the e1000e PHY service API and collects PHY-specific register numbers, page encoders, and bit masks used by `phy.c` and adapter-specific hardware files. It is the contract for copper PHY discovery, register access, reset, link setup, diagnostics, power, and selected BM/HV/IFE/82577 behavior.

## Important APIs and Data Structures
- Declares register access families: MDIC, M88, IGP, BM, BM2, HV, HV locked, and page-preserving HV accessors.
- Declares link setup/status helpers such as `e1000e_setup_copper_link()`, `e1000e_phy_has_link_generic()`, polarity checks, forced speed/duplex helpers, cable length helpers, and PHY info helpers.
- Declares reset/power helpers including `e1000e_phy_sw_reset()`, `e1000e_phy_hw_reset_generic()`, `e1000e_phy_reset_dsp()`, `e1000_power_up_phy_copper()`, and `e1000_power_down_phy_copper()`.
- Important macros include `BM_PHY_REG()`, `BM_PHY_REG_PAGE()`, and `BM_PHY_REG_NUM()` for encoded page/register offsets.
- Defines PHY family constants for IGP, BM, HV, 82577/82578, Kumeran, and IFE registers and status bits.

## Control Flow
This header has no executable control flow, but it shapes control flow in callers by separating unlocked and locked access APIs, by exposing family-specific setup routines, and by encoding special register pages. The BM/HV page macros determine whether `phy.c` takes the normal page-select path, the wakeup-page opcode path, or the HV debug-register path.

## Dependencies
- Requires `struct e1000_hw`, `enum e1000_phy_type`, `s32`, `u16`, `u32`, and `bool` definitions from surrounding e1000e headers.
- Uses Linux `BIT()` and PHY/MII constants that are available through the e1000e include stack.
- Depends on shared macros such as `MAX_PHY_REG_ADDRESS`, `PHY_PAGE_SHIFT`, and PHY ID constants from the driver headers.

## Integration Points
- Adapter-specific files include this header to assign `hw->phy.ops` callbacks and to tune PHY registers during hardware init.
- `phy.c` is the main implementation consumer; netdev and ethtool paths reach these declarations indirectly through the hardware operation tables.
- Power-management and wakeup code use the BM wakeup constants and D3 LPLU helpers.

## Risks
- The page/register encoding macros are subtle; an incorrect shift or mask changes physical MDIO addresses.
- Header declarations expose both locked and unlocked variants, so misuse by callers can cause double locking, missing locking, or stale page state.
- Constants here model hardware-specific bit layouts; accidental reuse across the wrong PHY family can silently program unrelated bits.

## Test and Build Signals
- Compile-time coverage should catch prototype drift between this header and `phy.c`.
- Runtime signals include correct PHY family selection, successful MDIO access across normal and page-encoded registers, link setup on M88/IGP/BM/HV/IFE/82577 devices, and working WOL page access.
