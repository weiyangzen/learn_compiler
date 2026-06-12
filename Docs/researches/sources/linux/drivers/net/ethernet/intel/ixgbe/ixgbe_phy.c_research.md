# Research: sources/linux/drivers/net/ethernet/intel/ixgbe/ixgbe_phy.c

## Purpose
`ixgbe_phy.c` implements generic PHY and module support for ixgbe hardware. It covers MDIO register access, Linux `mii_bus` registration, PHY identification and reset, copper autonegotiation, SFP/QSFP module detection and policy checks, EEPROM-based PHY init sequences, I2C byte and combined transactions, bit-banged I2C primitives, overtemperature checks, and copper PHY power control.

## Important APIs and Data Structures
- PHY identification APIs include `ixgbe_identify_phy_generic`, `ixgbe_get_phy_id`, `ixgbe_get_phy_type_from_id`, and `ixgbe_probe_phy`.
- Register access APIs include locked `ixgbe_read_phy_reg_generic` / `ixgbe_write_phy_reg_generic` and unlocked MDI forms `ixgbe_read_phy_reg_mdi` / `ixgbe_write_phy_reg_mdi`.
- Linux MDIO bus integration is provided by `ixgbe_mii_bus_init` and the clause 22/45 read/write callbacks, including x550em_a-specific wrappers that acquire extra semaphore bits.
- Link setup APIs include `ixgbe_setup_phy_link_generic`, `ixgbe_setup_phy_link_speed_generic`, `ixgbe_get_copper_link_capabilities_generic`, `ixgbe_check_phy_link_tnx`, and `ixgbe_setup_phy_link_tnx`.
- Module detection APIs include `ixgbe_identify_module_generic`, `ixgbe_identify_sfp_module_generic`, `ixgbe_identify_qsfp_module_generic`, and `ixgbe_get_sfp_init_sequence_offsets`.
- I2C APIs include `ixgbe_read_i2c_eeprom_generic`, `ixgbe_read_i2c_sff8472_generic`, `ixgbe_write_i2c_eeprom_generic`, `ixgbe_read_i2c_byte_generic`, unlocked variants, and combined 16-bit register transactions.
- Low-level I2C helpers drive start/stop, clock/data transitions, ACK polling, bus clear, and byte in/out using `IXGBE_I2CCTL(hw)`.

## Control Flow
PHY identification first establishes the software/firmware semaphore mask, then probes either the management-provided MDIO address or all possible PHY addresses. A successful MDIO probe reads device IDs and maps them to `enum ixgbe_phy_type`; unknown PHYs are further classified by PMA extended capabilities. Generic PHY reset checks for missing/none PHYs, overtemperature, and manageability veto before asserting the PHYXS reset bit and polling for completion.

MDIO register access programs `IXGBE_MSCA` for address/read/write cycles, waits for `IXGBE_MSCA_MDI_COMMAND` to clear, and reads or writes `IXGBE_MSRWD`. The `mii_bus` path wraps those operations in callbacks and registers a bus per adapter, with special x550em_a logic to avoid registering duplicate MDIO buses on shared SoC hardware.

Copper link setup reads supported speeds, updates autoneg advertisement registers for 10G, 5G, 2.5G, 1G, and 100M as supported by MAC/PHY capabilities, then restarts autoneg unless management firmware blocks reset. SFP/QSFP identification reads standardized EEPROM fields, classifies media type, vendor, and multispeed capability, enforces supported-module policy unless `allow_unsupported_sfp` or device caps allow any SFP, and marks `sfp_setup_needed` when the module type changes. I2C operations acquire the PHY semaphore when requested, bit-bang bus sequences with retries, clear the bus on failure, and return standard Linux errors.

## Dependencies
The file depends on `ixgbe.h` and `ixgbe_phy.h` for hardware state, PHY constants, device IDs, register macros, and operation callbacks. It uses Linux PCI, delay, polling, scheduler, MDIO, and MII infrastructure. It also relies on callback tables in `hw->mac.ops`, `hw->phy.ops`, and `hw->eeprom.ops`.

## Integration Points
MAC-specific setup code assigns these generic functions into the PHY operation table. Link-management code calls the setup and capability APIs. Module detection feeds SFP/QSFP type and PHY type into link setup and init-sequence programming. The MDIO bus registration exposes PHY access to kernel MDIO consumers. Thermal and power management paths use overtemperature and copper power helpers.

## Risks
- Many paths depend on correct software/firmware semaphore acquisition and release; missing release would block future PHY/I2C operations.
- I2C bit-banging is timing-sensitive and has different retry behavior for X550 and SFP probing.
- SFP/QSFP policy is hardware- and vendor-specific; changing classification or enforcement can reject valid modules or allow unstable unsupported modules.
- x550em_a MDIO bus ownership depends on PCI topology assumptions for C3000 SoCs.
- Reset and autoneg code intentionally honors management veto; forcing reset around that check could disrupt manageability firmware.

## Test and Build Signals
Build coverage should include MDIO, PCI, copper, SFP, and QSFP-capable ixgbe configurations. Runtime signals include successful PHY probe, correct `mii_bus` registration, expected `ethtool` link modes, successful SFP/QSFP insertion detection, stable I2C EEPROM reads, clean autoneg restart, and no stuck semaphore or I2C bus-clear loops. Hardware tests should cover 82599, X540, X550, X550EM, x550em_a, and e610 paths where available.
