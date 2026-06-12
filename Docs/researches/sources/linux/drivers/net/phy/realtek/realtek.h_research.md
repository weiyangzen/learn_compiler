# Research: sources/linux/drivers/net/phy/realtek/realtek.h

## Purpose
`realtek.h` is the small private Realtek PHY header shared by Realtek source files. It declares the hwmon initialization entry point used by the main driver when optional temperature monitoring is enabled.

## Important APIs/Data Structures
- Includes `<linux/phy.h>` for `struct phy_device`.
- Declares `int rtl822x_hwmon_init(struct phy_device *phydev);`.
- Uses a conventional include guard `REALTEK_H`.

## Control Flow
There is no runtime control flow. The header supplies a compile-time declaration.

## Dependencies
- Depends on phylib type declarations from `<linux/phy.h>`.
- The declared function is implemented in `realtek_hwmon.c` when the hwmon object is linked.

## Integration Points
- Included by Realtek implementation files that need to initialize RTL822x hwmon support.
- Connects the optional `realtek_hwmon.o` build unit to the rest of the Realtek driver.

## Risks
- If call sites are compiled when `realtek_hwmon.o` is not linked, the build must provide an alternate stub elsewhere or avoid the call.
- Signature changes must be synchronized with both `realtek_hwmon.c` and all Realtek main-driver call sites.

## Test/Build Signals
- Compile Realtek PHY with `CONFIG_REALTEK_PHY_HWMON=y` and `n` to validate the declaration and link behavior.
- Any change should include a clean build of the Realtek composite object.
