# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt76x02_phy.h

## Purpose
Shared PHY helper declarations and RSSI gain threshold inlines for mt76x02 devices.

## Important APIs/Data Structures
Defines `mt76x02_get_rssi_gain_thresh` and `mt76x02_get_low_rssi_gain_thresh` using external LNA state, and declares rate-power, path, bandwidth, band, VGA, and AGC helper functions.

## Control Flow
No standalone flow. Consumers call these helpers during channel setup/calibration and periodic gain adjustment to choose thresholds and program PHY registers.

## Dependencies
Depends on `mt76x02.h`, EEPROM-derived LNA state via chip-specific helpers, cfg80211 band/channel types, and shared rate-power state.

## Integration Points
Included by mt76x2 PHY and init files. It provides the common API layer between chip-specific calibration code and shared PHY register manipulation.

## Risks
Threshold inlines depend on `mt76x2_has_ext_lna` being visible to relevant consumers; misuse outside mt76x2-like contexts would be fragile. Prototype changes ripple through channel setup.

## Test/Build Signals
Compile coverage comes from PHY users. Runtime evidence is stable gain selection after scanning/channel changes and expected txpower/bandwidth programming.
