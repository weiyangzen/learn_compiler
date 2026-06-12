# Research: sources/linux/drivers/net/dsa/microchip/lan937x.h

## Purpose
`lan937x.h` declares LAN937x-specific operation hooks consumed by the common KSZ driver. It is the narrow interface between `ksz_common.c` and the LAN937x family implementation.

## Important APIs/Data Structures
- Switch lifecycle and setup: `lan937x_reset_switch()`, `lan937x_setup()`, `lan937x_teardown()`, `lan937x_switch_init()`, and `lan937x_switch_exit()`.
- Port and CPU-port configuration: `lan937x_port_setup()` and `lan937x_config_cpu_port()`.
- PHY/MDIO support: `lan937x_mdio_bus_preinit()`, `lan937x_create_phy_addr_map()`, `lan937x_r_phy()`, and `lan937x_w_phy()`.
- Link and interface support: `lan937x_phylink_get_caps()` and `lan937x_setup_rgmii_delay()`.
- Feature hooks: `lan937x_change_mtu()`, `lan937x_set_ageing_time()`, and `lan937x_tc_cbs_set_cinc()`.

## Control Flow
The header itself has no executable logic. `ksz_common.c` assigns these functions into `lan937x_dev_ops`, and common DSA callbacks invoke them through `dev->dev_ops` for LAN9370 through LAN9374 entries in `ksz_switch_chips[]`.

## Dependencies
- Uses `struct ksz_device`, `struct dsa_switch`, `struct phylink_config`, and integer types provided by the common include environment.
- The implementation is expected to share register helpers and metadata from `ksz_common.h`.

## Integration Points
- `lan937x_dev_ops` in `ksz_common.c` is the main integration point.
- LAN937x chip entries in `ksz_switch_chips[]` set this operation table, LAN937x masks/shifts, PTP capability, side-MDIO support, queue/IPM counts, and interface arrays.
- `ksz_spi.c` OF match entries select LAN937x chip data for SPI probing.

## Risks
- Prototype drift between this header and the implementation will break common operation table assignment.
- Missing or incorrect LAN937x operation implementations can affect common paths such as setup, PHY access, MTU changes, ageing, RGMII delays, and CBS offload.
- Since LAN937x uses side-MDIO support and different port layouts, errors in these hooks can cause probe success but broken PHY access.

## Test/Build Signals
- A successful build validates that all LAN937x symbols referenced by `ksz_common.c` are defined by the LAN937x implementation.
- Runtime validation should probe each LAN937x compatible, verify MDIO/PHY access, link capabilities, RGMII delay setup, MTU changes, ageing time, CBS offload when supported, and clean teardown.
