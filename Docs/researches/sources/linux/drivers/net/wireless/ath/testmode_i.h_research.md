# Research: sources/linux/drivers/net/wireless/ath/testmode_i.h

## Purpose
`testmode_i.h` defines the shared ath nl80211 testmode command and attribute contract for firmware test, WMI, and FTM operations.

## Important APIs and Data Structures
The header defines API version macros `ATH_TESTMODE_VERSION_MAJOR` and `ATH_TESTMODE_VERSION_MINOR`, payload limits `ATH_TM_DATA_MAX_LEN` and `ATH_FTM_EVENT_MAX_BUF_LENGTH`, `enum ath_tm_attr`, and `enum ath_tm_cmd`.

## Control Flow
There is no executable control flow. Testmode handlers use the enums to parse netlink attributes and switch on commands such as get-version, WMI command transport, UTF testmode start, and segmented FTM WMI.

## Dependencies
The header relies on nl80211 testmode infrastructure in consumers but does not include kernel headers in the viewed file.

## Integration Points
Ath-family drivers with `CONFIG_NL80211_TESTMODE` include this header to keep user/kernel command IDs and attributes consistent. The wcn36xx Makefile includes `testmode.o` when nl80211 testmode is enabled, though the implementation is outside this work item.

## Risks
Changing enum values or versioning incorrectly can break userspace test tools. Payload limits must match firmware and netlink handling to avoid truncation or oversized allocations.

## Test and Build Signals
Build with `CONFIG_NL80211_TESTMODE`. Tests should issue version, WMI, UTF start, and FTM commands and verify attribute validation, version reporting, and max payload handling.
