# Research: sources/linux/drivers/net/ethernet/tehuti/tn40_mdio.c

## Purpose

This file implements MDIO bus support for the TN40xx driver. It programs the TN40 hardware MDIO controller, exposes Clause 45 read/write callbacks through `struct mii_bus`, and creates software-node descriptions for AQR105-based cards that need firmware-node backed PHY discovery.

## Important APIs/Data Structures

- `TN40_MDIO_CMD_VAL()`, `TN40_MDIO_CMD_READ`, `TN40_MDIO_DEVAD_MASK`, and `TN40_MDIO_PRTAD_MASK` encode Clause 45 device and port addresses into TN40 MDIO command registers.
- `AQR105_FIRMWARE` names the PHY firmware file `tehuti/aqr105-tn40xx.cld`.
- `tn40_mdio_set_speed()` configures the hardware MDIO clock for 1 MHz or 6 MHz operation.
- `tn40_mdio_wait_nobusy()` polls `TN40_REG_MDIO_CMD_STAT` with `readx_poll_timeout_atomic()` until the controller is idle.
- `tn40_mdio_read_c45()` and `tn40_mdio_write_c45()` are the callbacks assigned to `mii_bus->read_c45` and `mii_bus->write_c45`.
- `tn40_swnodes_register()` fills the `struct tn40_nodes` storage embedded in `tn40_priv`.

## Control Flow

- `tn40_mdiobus_init()` allocates a devm-managed MDIO bus, sets its name, parent, ID, private pointer, and Clause 45 callbacks, then stores it in `priv->mdio`.
- For devices with `PCI_DEVICE_ID_TEHUTI_TN9510`, `tn40_mdiobus_init()` registers a software-node group containing an MDIO node and an `ethernet-phy@1` child with compatible ID, address, and firmware-name properties. It then attaches the MDIO software node to the bus device.
- The MDIO clock is set to 6 MHz before `devm_mdiobus_register()` publishes the bus.
- Reads wait for idle, write the encoded device/port command, write the target register address, wait again, issue a read command, wait for completion, and return the low 16 bits of the MDIO data register.
- Writes wait for idle, write command and address registers, write data, wait for completion, check the MDIO error bit, and return success or `-EIO`.
- `tn40_swnodes_cleanup()` removes firmware-node references and unregisters the software-node group for AQR105-based cards.

## Dependencies

- Internal `tn40_priv`, software-node storage, register offsets, and bit helpers from `tn40.h` and `tn40_regs.h`.
- Kernel PCI, netdevice, phylink, MDIO bus, software-node, firmware-property, polling, and device-managed allocation APIs.
- The MDIO controller register block at `TN40_REG_MDIO_CMD_STAT`, `TN40_REG_MDIO_CMD`, `TN40_REG_MDIO_DATA`, and `TN40_REG_MDIO_ADDR`.

## Integration Points

- Called from `tn40_probe()` before phylink registration so a PHY can be discovered on the registered MDIO bus.
- Provides `priv->mdio`, which `tn40_phy_register()` later uses with `phy_find_first()`.
- Software-node properties integrate non-DT/non-ACPI PCI cards with firmware-node based PHY and firmware loading flows.
- Firmware integration is declared through `MODULE_FIRMWARE(AQR105_FIRMWARE)`.

## Risks

- MDIO polling is atomic and timeout-bound. Slow or wedged hardware returns `-EIO`, preventing bus operations and likely probe completion.
- Software-node cleanup only applies to AQR105-based cards. Calling it with an uninitialized or partially initialized `priv->mdio` for those cards would be unsafe.
- The read path does not explicitly inspect `TN40_GET_MDIO_RD_ERR()` after reads, while the write path checks it after writes.
- Device IDs determine whether AQR105 software nodes are created. Unsupported boards with similar PHY requirements would not get the firmware-node metadata.
- The bus ID uses PCI domain and device ID; uniqueness depends on the chosen PCI ID components being sufficient for multiple devices.

## Test/Build Signals

- Build signal: `tn40xx.o` must link this file with `tn40.c` and `tn40_phy.c`.
- Probe signal: `tn40_mdiobus_init()` should register a bus named `tn40xx` with Clause 45 callbacks.
- AQR105 signal: TN9510 devices should expose software-node PHY metadata with `firmware-name = tehuti/aqr105-tn40xx.cld`.
- Failure signal: logs from `device_add_software_node` or `devm_mdiobus_register` failures indicate software-node or MDIO registration problems.
