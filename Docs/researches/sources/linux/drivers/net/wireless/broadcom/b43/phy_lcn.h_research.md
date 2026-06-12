# Research: sources/linux/drivers/net/wireless/broadcom/b43/phy_lcn.h

## Purpose
`phy_lcn.h` defines the compact public interface for the b43 LCN-PHY backend. It provides LCN-specific register macros, persistent PHY state, and the operation-table declaration consumed by the common driver.

## Important APIs/data structures
The header defines AFE control registers, RF control registers, and LCN table address/data registers: `B43_PHY_LCN_AFE_CTL1`, `B43_PHY_LCN_AFE_CTL2`, `B43_PHY_LCN_RF_CTL1` through `B43_PHY_LCN_RF_CTL7`, `B43_PHY_LCN_TABLE_ADDR`, `B43_PHY_LCN_TABLE_DATALO`, and `B43_PHY_LCN_TABLE_DATAHI`. `struct b43_phy_lcn` stores hardware power-control enabled/capable flags and the current TX power index. It declares `extern const struct b43_phy_operations b43_phyops_lcn`.

## Control flow
There is no runtime control flow in the header. `phy_lcn.c` uses the register constants during init, RF kill, analog switching, table access, and channel setup. The common PHY layer dispatches LCN behavior through `b43_phyops_lcn`.

## Dependencies
The header includes `phy_common.h` for shared PHY register address wrappers and common declarations. It forward-declares `struct b43_phy_operations` and relies on common b43 device types in the operation implementations.

## Integration points
`phy_lcn.c` is the direct consumer of this header. The common driver integrates the LCN backend through `b43_phyops_lcn` and stores a pointer to `struct b43_phy_lcn` inside the broader `struct b43_phy` state. Table helper code shares the table address/data register definitions.

## Risks
The small state struct leaves most calibration state implicit in hardware or local routines, so future feature work may need new persistent fields. Register macros use the OFDM address wrapper even for LCN-specific blocks; misuse outside the intended register space would be hard to diagnose. The current power-control fields are defined, but `phy_lcn.c` still treats hardware power control as incomplete.

## Test/build signals
Compile signals include successful inclusion by `phy_lcn.c` and successful linkage of `b43_phyops_lcn`. Runtime signals are indirect: LCN table writes should use the defined table registers, RF kill should touch the RF control registers without invalid masks, and TX power-control state should remain initialized across allocation and prepare phases.
