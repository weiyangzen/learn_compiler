# Research: sources/linux/drivers/net/wireless/ath/regd.h

## Purpose
`regd.h` declares shared ath regulatory constants, country-code enums, CTL groups, and exported regulatory helper prototypes.

## Important APIs and Data Structures
Important definitions include `enum ctl_group`, CTL constants (`SD_NO_CTL`, `NO_CTL`, `CTL_11A`, etc.), regulatory flags (`COUNTRY_ERD_FLAG`, `WORLDWIDE_ROAMING_FLAG`), world SKU masks, channel bandwidth constants, `struct country_code_to_enum_rd`, and the large `enum CountryCode`. The header also declares ath regulatory functions implemented in `regd.c`.

## Control Flow
There is no runtime control flow. It provides constants and declarations consumed by regulatory initialization and drivers.

## Dependencies
The header includes Linux nl80211, cfg80211, and `ath.h`, tying it to kernel wireless regulatory types and `struct ath_regulatory`.

## Integration Points
`regd.c` uses the country and CTL constants directly. Ath drivers include this header to initialize regulatory state, apply notifier logic, and query CTL values.

## Risks
Country codes and regulatory constants are externally meaningful; mistakes can cause incorrect channel availability or transmit power behavior. The enum is large and manually maintained, so table consistency with `regd_common.h` is essential.

## Test and Build Signals
Build signals include clean inclusion with cfg80211/mac80211 headers. Regulatory tests should confirm country enum values map to expected `allCountries` entries and that driver code sees the correct exported prototypes.
