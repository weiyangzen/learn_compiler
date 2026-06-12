# Research: sources/linux/drivers/net/dsa/microchip/lan937x_main.c

## Purpose

This file implements the LAN937x-specific DSA switch logic for the Microchip KSZ family. It provides chip-variant PHY address mapping, VPHY indirect PHY access, reset/setup paths, CPU-port configuration, MTU and ageing programming, RGMII delay setup, phylink capability reporting, and a CBS helper for credit increment programming.

## Important APIs/Data Structures

- `lan937x_create_phy_addr_map()` fills `ksz_device::phy_addr_map` from per-chip tables and optional side-MDIO strap offsets.
- `lan937x_mdio_bus_preinit()`, `lan937x_r_phy()`, and `lan937x_w_phy()` prepare and expose internal PHY access through VPHY registers.
- `lan937x_reset_switch()`, `lan937x_switch_init()`, `lan937x_setup()`, `lan937x_teardown()`, and `lan937x_switch_exit()` form the device lifecycle hooks consumed by the broader KSZ driver.
- `lan937x_port_setup()` and `lan937x_config_cpu_port()` program tail tagging, queue split, priority, flow control, and port membership for CPU and user ports.
- `lan937x_change_mtu()`, `lan937x_set_ageing_time()`, `lan937x_phylink_get_caps()`, and `lan937x_setup_rgmii_delay()` implement DSA-facing behavioral operations.
- Static `lan9370_phy_addr` through `lan9374_phy_addr` encode variant-specific port-to-internal-PHY layouts, using `LAN937X_NO_PHY` for MAC-only ports.

## Control Flow

- Initialization starts with `lan937x_switch_init()`, which derives `dev->port_mask`, then common KSZ setup calls `lan937x_setup()` to enable MAC behaviors, freezeable MIB counters, disabled output clocks, and disabled global VPHY support.
- Before MDIO child buses are used, `lan937x_mdio_bus_preinit()` clears `SW_PHY_REG_BLOCK` and selects either `VPHY_MDIO_INTERNAL_ENABLE` for side MDIO or `VPHY_SPI_INDIRECT_ENABLE` for SPI indirect access.
- PHY address mapping is direct when side MDIO is not used. With side MDIO, `REG_SW_CFG_STRAP_VAL` determines one of four offsets, and the selected chip table is copied into `dev->phy_addr_map`.
- Internal PHY reads and writes compute a port-local T1 or TX PHY register address with `lan937x_vphy_ind_addr_wr()`, start the VPHY transaction, then poll `VPHY_IND_BUSY` until completion.
- CPU-port setup walks DSA CPU ports, chooses the first supported CPU port, enables tail tagging, and disables user ports through STP state until DSA later brings them up.
- Runtime operations update hardware registers directly: MTU writes `PORT_MAX_FR_SIZE`, ageing splits the requested time across multiplier and 20-bit period fields, and RGMII delay updates tune-adjust fields followed by DLL reset.

## Dependencies

- Depends on KSZ common infrastructure through `struct ksz_device`, `ksz_read/write/rmw` helpers, `ksz_regmap_8/16`, `ksz9477_port_queue_split()`, and `ksz_port_stp_state_set()`.
- Uses DSA helpers such as `dsa_switch_for_each_cpu_port()`, `dsa_switch_for_each_user_port()`, `dsa_user_ports()`, `dsa_upstream_port()`, and `dsa_is_cpu_port()`.
- Uses Linux kernel register and polling helpers including `regmap_update_bits()`, `regmap_read_poll_timeout()`, `FIELD_GET()`, `FIELD_PREP()`, and `DIV_ROUND_UP()`.
- Register names and bit definitions come from `lan937x_reg.h`; chip IDs and capability arrays come from the surrounding LAN937x/KSZ headers.

## Integration Points

- The file is integrated into the Microchip KSZ DSA driver rather than registering a standalone module driver. Its exported functions are called by the bus-specific KSZ probe/setup layer.
- Phylink integration is via `lan937x_phylink_get_caps()` and `lan937x_setup_rgmii_delay()`, which reflect internal PHY, TX PHY, and RGMII capabilities into DSA/phylink state.
- MDIO integration covers both side-MDIO and SPI-backed PHY access, making strap-derived PHY addresses important for device-tree PHY discovery.
- DSA switch operation integration includes CPU port tagging, VLAN filtering globality, port membership, STP disable on user ports, and per-port MTU changes.
- Traffic control integration is narrow: `lan937x_tc_cbs_set_cinc()` writes the MTI credit increment register used by CBS offload code elsewhere.

## Risks

- The side-MDIO PHY map depends on strap bits and chip ID tables. A wrong table entry or offset can make PHY probing attach to the wrong logical port.
- `lan937x_internal_phy_read()` returns `0xffff` for ports without internal PHYs through an `int` return path, while real errors are negative; callers must treat that as no device, not success data.
- VPHY indirect access has short polling timeouts. Slow or blocked hardware transactions will surface as read/write failures during PHY probing.
- `lan937x_set_ageing_time()` has nontrivial unit switching between seconds and microsecond interpretation; edge cases around fractional milliseconds and maximum values are easy to regress.
- `lan937x_port_setup()` ignores return values from several configuration writes, so a partial programming failure may only appear later as link or forwarding misbehavior.
- RGMII delay programming uses fixed characterization values per RGMII port; mismatched board timing cannot be corrected here except through the boolean delay requests stored in `ksz_port`.

## Test/Build Signals

- Build signal: the file requires the Microchip KSZ/LAN937x headers and DSA/phylink types to compile together; unresolved chip IDs, register masks, or KSZ helpers indicate integration breakage.
- Probe signal: successful switch setup should log no `failed to preinit the MDIO bus`, `Failed to read phy register`, or `Failed to write phy register` errors.
- Hardware signal: PHYs should enumerate at strap-adjusted side-MDIO addresses for LAN9370 through LAN9374 variants, while non-PHY ports remain skipped.
- DSA signal: CPU ports should receive tail tags, user ports should begin disabled, and changing MTU or ageing time through bridge/iproute2 should update the corresponding switch registers.
- Link signal: RGMII CPU/user links using requested RX/TX delays should come up at expected speeds without timing-related packet loss.
