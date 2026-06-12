# Research: sources/linux/drivers/net/wireless/intel/ipw2x00/ipw.h

## Purpose
This header provides a shared cipher-suite list for Intel ipw2100/ipw2200-era wireless drivers.

## Important APIs/Data Structures
`ipw_cipher_suites` is a static constant array containing `WLAN_CIPHER_SUITE_WEP40`, `WLAN_CIPHER_SUITE_WEP104`, `WLAN_CIPHER_SUITE_TKIP`, and `WLAN_CIPHER_SUITE_CCMP`.

## Control Flow
There is no runtime flow in the header. Each translation unit that includes it gets its own internal-linkage copy of the cipher-suite array for use in wireless capability registration.

## Dependencies
It includes `<linux/ieee80211.h>` for cipher suite constants.

## Integration Points
ipw2x00 driver code can reference this array when describing supported ciphers to cfg80211 or related wireless registration paths.

## Risks
The array is `static const` in a header, so every including C file gets a separate copy; that is acceptable for a small list but should be considered if expanded. The list omits newer ciphers, matching the legacy hardware/software stack but limiting advertised security capabilities.

## Test/Build Signals
Compile ipw2x00 driver users. Runtime validation should confirm advertised cipher suites match WEP40, WEP104, TKIP, and CCMP and that association/security setup paths reject unsupported modern ciphers.
