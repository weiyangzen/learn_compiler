# Research: sources/linux/drivers/net/ethernet/intel/ixgbe/ixgbe_phy.h

## Purpose
`ixgbe_phy.h` declares ixgbe PHY, SFP/QSFP, CS4227, flow-control, I2C timing, and thermal constants, plus the public PHY helper APIs implemented in `ixgbe_phy.c`. It is the contract for low-level PHY register access, link setup, module identification, I2C access, and copper PHY power management.

## Important APIs and Data Structures
- SFP/QSFP EEPROM offsets and bitmasks identify module type, compatibility codes, cable technology, SFF-8472 support, vendor OUI, connector type, length, and device technology.
- CS4227 and port-expander constants describe retimer IDs, reset state, EEPROM status, speed and EDC programming registers, delays, and I2C addresses.
- Flow-control constants `IXGBE_TAF_SYM_PAUSE` and `IXGBE_TAF_ASM_PAUSE` name advertised pause bits.
- I2C timing constants define standard-mode start, stop, high/low, data, rise/fall, and bus-free delays.
- Exported APIs cover MDIO bus init, PHY identification/reset, locked and unlocked MDIO access, generic and TNX link setup, copper capabilities, reset-veto checks, SFP/QSFP identification, SFP init sequence lookup, I2C byte/combined transactions, overtemperature detection, and copper PHY power control.

## Control Flow
The header itself has no runtime control flow. It organizes constants that drive the control decisions in `ixgbe_phy.c`: media EEPROM reads select SFP/QSFP type, CS4227 constants guide retimer handling, I2C timing values shape bit-banged transactions, and exported prototypes provide the callable sequence for identify, configure, reset, and operate PHY hardware.

## Dependencies
The file includes `ixgbe_type.h` for `struct ixgbe_hw`, `ixgbe_link_speed`, PHY types, and register definitions. It also assumes kernel integer types and `BIT()` availability through included ixgbe/kernel headers.

## Integration Points
MAC-specific ixgbe code uses these prototypes to populate `hw->phy.ops`. `ixgbe_phy.c` is the direct implementation. Other driver files can call the declared helpers when probing media, configuring link speed, reading module EEPROM, registering MDIO, or handling copper PHY low-power mode.

## Risks
- EEPROM offsets and bit definitions mirror hardware and SFF specifications; incorrect edits can misclassify modules.
- Timing constants are used directly by bit-banged I2C; reducing delays can cause intermittent module access failures.
- Exported prototypes expose both locked and unlocked I2C/MDIO accessors, so callers must select the correct variant for their locking context.
- CS4227 constants encode retimer-specific behavior and should not be generalized to unrelated PHYs.

## Test and Build Signals
Build signals come from compiling `ixgbe_phy.c` and any MAC-specific files that assign these helpers. Runtime validation includes module EEPROM reads at addresses `0xA0` and `0xA2`, successful MDIO clause 22/45 access, correct link advertisements, overtemperature reads on TN devices, and copper power transitions without manageability conflicts.
