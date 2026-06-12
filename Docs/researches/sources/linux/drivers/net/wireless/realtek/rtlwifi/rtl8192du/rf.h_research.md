# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192du/rf.h

## Purpose
This header exposes the small RTL8192DU RF setup API used by PHY initialization. It declares RF6052 configuration and helper routines for temporarily enabling or powering down the other PHY in dual-MAC hardware modes.

## Important APIs/Data Structures
- `rtl92du_phy_rf6052_config()` performs RF path configuration.
- `rtl92du_phy_enable_anotherphy()` powers and enables another PHY when cross-PHY table loading is required.
- `rtl92du_phy_powerdown_anotherphy()` reverses temporary cross-PHY power-on state.
- The only visible data type is `struct ieee80211_hw`, with a `bool bmac0` flag selecting the peer-MAC direction.

## Control Flow
The header has no executable flow. Its API shape indicates that RF setup can either run as the main RF6052 configuration path or as lower-level cross-PHY power helpers.

## Dependencies
- Uses include guards and assumes `struct ieee80211_hw` and `bool` are defined by includers.
- The implementations depend on RTL8192D MAC/PHY register definitions and rtlwifi hardware access helpers.

## Integration Points
- Included by `phy.c` so PHY configuration can invoke RF6052 setup.
- Implemented by `rf.c`.
- The cross-PHY helpers coordinate with HAL state flags used by BB/RF register access paths.

## Risks
- `bmac0` is compact but easy to misread; callers must pass the correct direction for MAC0-versus-MAC1 access.
- Header consumers need the right include order because this file does not include the type provider itself.

## Test/Build Signals
- Compile-time prototype matching with `rf.c` is the main signal.
- Dual-interface hardware initialization is the runtime signal that these declarations are connected correctly to the PHY setup path.
