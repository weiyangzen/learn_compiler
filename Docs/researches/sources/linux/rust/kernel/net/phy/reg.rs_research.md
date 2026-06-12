# Research: sources/linux/rust/kernel/net/phy/reg.rs

## Purpose
This file provides typed PHY register access for IEEE 802.3 clause 22 and clause 45 register namespaces. It lets `phy::Device` expose a unified `read`, `write`, and `genphy_read_status` interface over different register addressing schemes.

## Important APIs/data structures
`Register` is a sealed trait implemented only inside the crate. `C22` represents a 5-bit clause 22 register and provides constants for standard registers plus `vendor_specific<N>()` with a compile-time range check. `Mmd` represents a clause 45 MMD device address. `C45` stores an `Mmd` plus a 16-bit register number.

## Control flow
For `C22`, reads and writes call `mdiobus_read` and `mdiobus_write` using `phydev.mdio.bus`, address, and the register number. `C22::read_status` calls `genphy_read_status`. For `C45`, reads and writes call `phy_read_mmd` and `phy_write_mmd`, and status uses `genphy_c45_read_status`. All C return values are normalized through `to_result`, with successful read values cast to `u16`.

## Dependencies
The file depends on `super::Device`, PHY and MDIO bindings, `uapi` MDIO MMD constants, `build_assert!`, and the kernel error helpers.

## Integration points
`phy::Device::read`, `write`, and `genphy_read_status` are generic over `reg::Register`, so PHY driver code can use either `C22` constants or `C45::new(Mmd, regnum)` with the same device methods.

## Risks
The sealed trait prevents external unsound register namespaces, but raw C access still depends on the `Device` wrapper's callback-context validity. Clause 22 vendor-specific registers are restricted at compile time, while clause 45 register numbers are accepted directly.

## Test/build signals
There are no local tests. Build signals include availability of MDIO/PHY bindings, uapi constants, compile-time assertion support for vendor-specific C22 registers, and downstream PHY driver compilation using both register families.
