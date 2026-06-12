# Research: sources/linux/drivers/net/phy/qcom/qcom.h

## Purpose
`qcom.h` is the shared private header for Qualcomm/Atheros PHY drivers. It defines register addresses, bit fields, cable-test encodings, LED encodings, statistic data structures, and helper prototypes used by the qcom PHY source files.

## Important APIs/Data Structures
- AT803x register definitions cover function control, specific status, interrupts, smart speed/downshift, cable diagnostics, debug registers, WoL MAC address registers, and hibernation bits.
- QCA808x definitions cover status speed fields, cable-diagnostics MMD registers and result encodings, LED global/pattern/force fields, and packet/error counter registers.
- `enum stat_access_type` identifies plain PHY versus MMD stat access.
- `struct at803x_hw_stat` describes named hardware counters.
- `struct at803x_ss_mask` parameterizes status decoding for devices with different speed bit positions.
- `struct qcom_phy_hw_stats` stores accumulated RX/TX packet and error counts.
- Function prototypes expose all shared helpers implemented in `qcom-phy-lib.c`.

## Control Flow
There is no runtime control flow in the header. It provides compile-time constants and prototypes consumed by the concrete qcom PHY drivers.

## Dependencies
- Requires kernel bit macros such as `BIT`, `GENMASK`, `FIELD_PREP`, and phylib types through including source files.
- Helper prototypes depend on `struct phy_device`, ethtool structures, and LED brightness types being available in including translation units.

## Integration Points
- Included by `at803x.c`, `qca807x.c`, `qca808x.c`, `qca83xx.c`, and `qcom-phy-lib.c`.
- Serves as the ABI boundary between the common helper object and per-device qcom modules.
- Encodes common LED and cable-test semantics shared by QCA807x and QCA808x drivers.

## Risks
- Register definitions are hardware contracts; changing masks or encodings can silently break multiple drivers.
- Shared LED force-mode definitions are reused across device families and must remain compatible.
- The header intentionally does not namespace every constant by source file, so new definitions should avoid collisions and preserve meaning.
- Helper prototypes must stay synchronized with exported implementations in `qcom-phy-lib.c`.

## Test/Build Signals
- Any change should compile all qcom PHY drivers, not only one user.
- Runtime smoke tests should cover at least one AT803x user and one QCA807x/QCA808x user because they exercise different subsets of the shared definitions.
