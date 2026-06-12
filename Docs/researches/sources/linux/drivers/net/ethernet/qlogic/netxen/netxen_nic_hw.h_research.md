# Research: sources/linux/drivers/net/ethernet/qlogic/netxen/netxen_nic_hw.h

## Purpose
- Provides NetXen NIC hardware-facing constants, bitfield helper macros, PHY/MAC register field definitions, and CRB window translation data structures shared by the hardware implementation and the rest of the driver.
- Acts as the small hardware abstraction companion to `netxen_nic_hw.c`, keeping register field manipulation macros near the hardware documentation comments.

## Important APIs/Data Structures
- Declares `struct netxen_adapter` and `void netxen_nic_set_link_parameters(struct netxen_adapter *adapter)`.
- Defines global hardware bounds such as `NETXEN_MEMADDR_MAX` and `NETXEN_PCI_MAPSIZE_BYTES`.
- Provides bitfield helpers for GbE MAC config, MII management, XG pause control, GbE pause masks, PHY status/speed/duplex/link, NIU mode, and XG soft reset.
- Defines PHY MII register address constants such as `NETXEN_NIU_GB_MII_MGMT_ADDR_STATUS`, `NETXEN_NIU_GB_MII_MGMT_ADDR_PHY_STATUS`, and `NETXEN_NIU_GB_MII_MGMT_ADDR_AUTONEG`.
- Defines multicast/promiscuous mode constants: `NETXEN_NIU_NON_PROMISC_MODE`, `NETXEN_NIU_PROMISC_MODE`, and `NETXEN_NIU_ALLMULTI_MODE`.
- Defines `crb_128M_2M_sub_block_map_t` and `crb_128M_2M_block_map_t`, the data structures consumed by `netxen_nic_hw.c` for CRB address translation.

## Control Flow
- This header has no executable control flow, but its macros are used inline at call sites to set, clear, and extract hardware register bits.
- Link parameter discovery in `netxen_nic_hw.c` reads PHY status and uses `netxen_get_phy_link()`, `netxen_get_phy_speed()`, and `netxen_get_phy_duplex()` to update software link state.
- CRB mapping code uses the declared map structs to decide whether an internal 128 MB CRB address has a direct 2 MB mapping or requires indirect window access.

## Dependencies
- Depends on common driver definitions for `NETXEN_PCI_MAPSIZE` and the full `struct netxen_adapter` type from `netxen_nic.h`.
- Uses fixed-width integer assumptions from kernel C headers included by source files before or alongside this header.
- Most macros depend on callers passing mutable lvalues for setters, because they update the provided expression with `|=` or `&=`.

## Integration Points
- Included by `netxen_nic_hw.c`, `netxen_nic_init.c`, and `netxen_nic_main.c`.
- Exposes the link-parameter API used by periodic link polling and open paths.
- Supplies register field helpers used when programming NIU MAC, MII management, flow control, and PHY-derived link state.
- Supplies CRB map data types used by the static `crb_128M_2M_map` table in `netxen_nic_hw.c`.

## Risks
- Setter macros evaluate their argument as a mutable expression and have no type safety; passing expressions with side effects would be unsafe.
- Bit positions are hard-coded from hardware documentation; any mismatch with silicon revision behavior would be hard to detect at compile time.
- Several macros use unadorned integer shifts such as `1 << 31`; callers rely on C integer promotion and target widths remaining compatible with 32-bit register fields.
- Header comments describe hardware behavior but do not enforce register sequencing requirements.

## Test/Build Signals
- Build failures here usually surface as missing register constants, unknown `NETXEN_PCI_MAPSIZE`, or macro misuse in the including C files.
- Runtime validation is indirect: correct link speed/duplex/autoneg reporting, MAC flow-control programming, and CRB translation behavior show the macros match hardware expectations.
