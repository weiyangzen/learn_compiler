# Research: sources/linux/drivers/net/ethernet/smsc/smsc911x.h

## Purpose
This header defines the register map, chip IDs, bitfields, constants, debug macros, and extension hooks used by the SMSC LAN911x/LAN921x Ethernet platform driver.

## Important APIs/Data Structures
- Chip ID constants identify LAN9115/6/7/8, LAN9215/6/7/8, LAN9210/1, LAN9220/1, LAN9250, and LAN89218 variants.
- FIFO and NAPI constants include `TX_FIFO_LOW_THRESHOLD`, `SMSC911X_EEPROM_SIZE`, and `SMSC_NAPI_WEIGHT`.
- Register definitions cover direct device registers such as `RX_DATA_FIFO`, `TX_DATA_FIFO`, `RX_STATUS_FIFO`, `TX_STATUS_FIFO`, `ID_REV`, `INT_CFG`, `INT_STS`, `INT_EN`, `FIFO_INT`, `RX_CFG`, `TX_CFG`, `HW_CFG`, `PMT_CTRL`, `GPIO_CFG`, `MAC_CSR_CMD`, `MAC_CSR_DATA`, `AFC_CFG`, `E2P_CMD`, and `RESET_CTL`.
- Indirect MAC register definitions include `MAC_CR`, `ADDRH`, `ADDRL`, `HASHH`, `HASHL`, `MII_ACC`, `MII_DATA`, `FLOW`, `VLAN1`, `VLAN2`, `WUFF`, and `WUCSR`.
- Hook macros `SMSC_INITIALIZE()` and `smsc_get_mac()` allow architecture-specific override when `CONFIG_SMSC911X_ARCH_HOOKS` supplies `<asm/smsc911x.h>`.

## Control Flow
The header has no executable lifecycle. Its constants drive the C driver's probe, reset, IRQ, MDIO, TX/RX FIFO, multicast, EEPROM, and PM flows. The driver reads `ID_REV` to classify hardware, waits on busy bits such as `MAC_CSR_CMD_CSR_BUSY_`, `MII_ACC_MII_BUSY_`, and `E2P_CMD_EPC_BUSY_`, and programs interrupt enable/status masks using the named bit definitions.

## Dependencies
- Linux MII and SMSC PHY definitions through included headers in the implementation path.
- Architecture hook support through optional `<asm/smsc911x.h>`.
- The constants are consumed by `smsc911x.c` and by any architecture-specific hook that customizes initialization or MAC address retrieval.

## Integration Points
- The register map is the local contract between `smsc911x.c` and the LAN911x hardware.
- PHY-specific values such as `LAN9118_PHY_ID`, `MII_INTSTS`, `MII_INTMSK`, and pause-advertisement masks integrate the driver with PHYLIB behavior.
- Hook macros provide integration with board code that needs special initialization or nonstandard MAC address sourcing.

## Risks
- Register constants are low-level hardware ABI. Any incorrect offset or bit definition affects reset, interrupt routing, FIFO movement, MDIO, or EEPROM operations.
- Some bits are chip-family specific, such as reset handling for LAN9250 and external PHY support on selected devices; using a bit outside its supported generation can break bring-up.
- Debug macros compile to `no_printk()` unless `USE_DEBUG` is raised, so diagnostic visibility may be lower than expected in normal builds.

## Test/Build Signals
- Compile-time signal is successful inclusion by `smsc911x.c` across PM, OF, ACPI, and architecture-hook configurations.
- Runtime signals include successful `BYTE_TEST`/`ID_REV` probing, MAC CSR access without busy timeouts, MDIO reads/writes completing, interrupts matching `INT_STS`/`INT_EN` bits, and EEPROM commands clearing busy/timeout flags.
