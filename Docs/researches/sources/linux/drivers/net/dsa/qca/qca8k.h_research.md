# Research: sources/linux/drivers/net/dsa/qca/qca8k.h

## Purpose
This header is the shared contract for the QCA8K DSA driver. It defines register addresses, bitfields, chip IDs, constants, private state structures, LED/PCS/MIB/FDB data structures, inline helpers, and prototypes shared by `qca8k-common.c`, `qca8k-8xxx.c`, and optional LED support.

## Important APIs/Data Structures
- Register definitions cover global control, MDIO master, LED controls, port status, SGMII/RGMII pad controls, EEE, ATU/FDB, VTU/VLAN, lookup, trunk/LAG, HOL, and MIB blocks.
- `struct qca8k_priv` is the central driver state for switch ID, regmap, buses, DSA switch, locks, management transport, PCS state, and LEDs.
- `struct qca8k_match_data` and `struct qca8k_info_ops` describe chip variants and optional chip operations.
- `struct qca8k_mgmt_eth_data` and `struct qca8k_mib_eth_data` support Ethernet management operations.
- `struct qca8k_pcs`, `struct qca8k_led`, `struct qca8k_mib_desc`, and `struct qca8k_fdb` model major switch subsystems.
- Function prototypes publish common DSA helpers to the chip-specific implementation.

## Control Flow
The header has no runtime control flow. It shapes control flow by defining the register commands, masks, and state used by the C files. Inline `qca8k_port_to_phy()` maps DSA user ports to internal PHY addresses for legacy MDIO layouts.

## Dependencies
- Linux regmap, GPIO, LED, delay, and QCA DSA tag headers.
- Kernel bitfield macros such as `GENMASK`, `BIT`, `FIELD_PREP`, and `FIELD_GET`.
- DSA, phylink, switchdev, ethtool, and netdevice types referenced by function prototypes through included or transitive headers.

## Integration Points
- `qca8k-common.c` uses the register definitions and exported private state for shared DSA operations.
- `qca8k-8xxx.c` uses the chip IDs, match data, regmap table, MDIO structures, and PCS definitions for probe/setup.
- `qca8k-leds.c` uses the LED register macros and LED structs.
- Internal PHY drivers consume `get_phy_flags()` values derived from fields in this state.

## Risks
- A changed bit mask or shift affects every call site and can misprogram hardware globally.
- Struct layout changes can break assumptions between the common, chip-specific, LED, and tag-management paths.
- LED constants include hardware-specific packing rules; incorrect definitions produce wrong LED behavior without compile errors.
- Public prototypes must remain synchronized with the C implementations or composite builds will fail.

## Test/Build Signals
- Build signal: all QCA8K source files include this header, so type or prototype drift fails compilation quickly.
- Runtime signal: switch ID validation, register access, VLAN/FDB operations, MIB reads, LED control, and PCS setup depend on these definitions.
- Review signal: changes to register macros should be validated against hardware documentation and by targeted bridge/VLAN/link tests.
