# Research: sources/linux/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_mdio.c

## Purpose

`hclge_mdio.c` implements MDIO/PHY integration for the HNS3 PF driver. It exposes Linux `mii_bus` read/write callbacks backed by HCLGE firmware command descriptors, registers the MDIO bus for an external PHY, connects/disconnects the PHY to the PF netdev, adjusts MAC speed/duplex and flow control on PHY link changes, and provides direct PHY register read/write helpers.

## Important APIs and Data Structures

- `struct hclge_mdio_cfg_cmd` is the firmware descriptor payload for clause 22 MDIO operations. It carries control bits, PHY id, register address, write data, read data, and status.
- `hclge_mdio_write()` and `hclge_mdio_read()` are `mii_bus` callbacks using `HCLGE_OPC_MDIO_CONFIG`.
- `hclge_mac_mdio_config()` allocates/registers a managed MDIO bus and stores `mac->phydev` and `mac->mdio_bus`.
- `hclge_mac_connect_phy()` connects the discovered PHY to the PF netdev using `phy_connect_direct()`, constrains supported/advertised link modes, and applies Marvell PHY LED flags.
- `hclge_mac_disconnect_phy()`, `hclge_mac_start_phy()`, and `hclge_mac_stop_phy()` manage PHY lifecycle.
- `hclge_read_phy_reg()` and `hclge_write_phy_reg()` use `HCLGE_OPC_PHY_REG` for firmware-mediated PHY register access.
- `hclge_mac_adjust_link()` is the PHY callback that reconfigures MAC speed/duplex and flow control when the PHY reports link up.

## Control Flow

At setup time `hclge_mac_mdio_config()` checks `hdev->hw.mac.phy_addr`. Address `255` means no PHY is connected, while addresses beyond `PHY_MAX_ADDR` fail with `-EINVAL`. For a valid PHY it allocates a devm-managed `mii_bus`, installs the read/write callbacks, registers the bus with a mask that exposes only the configured PHY address, looks up the PHY, and stores it in MAC state.

MDIO reads and writes first reject operations if `HCLGE_COMM_STATE_CMD_DISABLE` is set. They fill a descriptor with PHY id, PHY register, start/ST/op bits, and optional write data, send the command, then return either command status or read data. Reads additionally check the MDIO status bit and return `-EIO` on read-data error.

During netdev bring-up, `hclge_mac_connect_phy()` attaches the PHY. Link adjustment ignores link-down notifications; on link-up it calls `hclge_cfg_mac_speed_dup()` with the PHY speed/duplex, updates requested MAC speed/duplex, then calls `hclge_cfg_flowctrl()`. Start/stop helpers wrap `phy_loopback(false)`, `phy_start()`, and `phy_stop()`.

## Dependencies

- Linux PHY/MDIO APIs: `mii_bus`, `mdiobus_register()`, `mdiobus_get_phy()`, `phy_connect_direct()`, `phy_disconnect()`, `phy_start()`, `phy_stop()`, linkmode helpers, and Marvell PHY flags.
- Local command and PF definitions from `hclge_cmd.h`, `hclge_main.h`, and `hclge_mdio.h`.
- Firmware command opcodes `HCLGE_OPC_MDIO_CONFIG` and `HCLGE_OPC_PHY_REG`.
- HCLGE PF helpers `hclge_get_vport()`, `hclge_cfg_mac_speed_dup()`, and `hclge_cfg_flowctrl()`.

## Integration Points

- PF initialization calls `hclge_mac_mdio_config()` when a board has an external PHY address.
- MAC/netdev open paths call connect/start; stop/remove paths call stop/disconnect.
- PHY link-state changes feed back into MAC configuration through `hclge_mac_adjust_link()`.
- Other PF code can use `hclge_read_phy_reg()` and `hclge_write_phy_reg()` for PHY page/register manipulation, including MDIX/status features defined in `hclge_main.h`.

## Risks

- The MDIO callbacks are synchronous firmware commands; they fail with `-EBUSY` while command queues are disabled, so callers need reset-safe behavior.
- `hclge_mac_adjust_link()` only acts on link-up and does nothing on link-down; link-down handling must be covered elsewhere in the driver.
- `hclge_mac_stop_phy()` fetches the PHY through `netdev->phydev`, while other helpers use `hdev->hw.mac.phydev`; mismatches during teardown could matter.
- Clause 22 register fields mask PHY ids and register numbers to five bits, so this path is not a generic clause 45 MDIO implementation.
- Bus unregister on `mdiobus_get_phy()` failure is manual even though allocation is devm-managed; teardown paths need to ensure the registered bus is also unregistered outside this failure case.

## Test and Build Signals

- Compile with PHYLIB and Marvell PHY support paths available.
- Probe logs should report no PHY for `phy_addr == 255`, reject invalid addresses, or register `"hisilicon MII bus"` for valid external PHYs.
- Runtime validation should include `ethtool` link mode advertisement, PHY attach messages, link-up MAC speed/duplex programming, and flow-control reconfiguration.
- Error tests should cover command queue disabled, MDIO command failure, MDIO read status error, missing PHY after bus registration, and failed `phy_connect_direct()`.
