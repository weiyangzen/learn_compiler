# Research: sources/linux/drivers/net/wireless/ath/ath10k/testmode_i.h

## Purpose
Defines the private userspace ABI constants for ath10k cfg80211 testmode commands and attributes.

## Important APIs/Data Structures
Important constants are `ATH10K_TESTMODE_VERSION_MAJOR`, `ATH10K_TESTMODE_VERSION_MINOR`, `ATH10K_TM_DATA_MAX_LEN`, and `ATH_FTM_EVENT_MAX_BUF_LENGTH`. `enum ath10k_tm_attr` defines command, binary data, WMI command ID, version, and WMI op version attributes. `enum ath10k_tm_cmd` defines GET_VERSION, UTF_START, UTF_STOP, WMI, and the legacy TLV command alias.

## Control Flow
There is no runtime flow. `testmode.c` uses these enums to parse netlink attributes, validate payload sizes, dispatch commands, and format event/reply messages.

## Dependencies
Depends only on kernel integer conventions used by netlink policy definitions in the implementation. The comments define compatibility rules for version bumps.

## Integration Points
Factory/user test tools must use the same numeric command and attribute IDs. The alias where `ATH10K_TM_CMD_TLV` equals GET_VERSION is intentionally disambiguated by the presence of `ATH10K_TM_ATTR_DATA`.

## Risks
This is a userspace ABI. Renumbering attributes or commands breaks existing tooling. The TLV alias is subtle and can confuse parsers or future extensions if command dispatch does not preserve the data-attribute distinction.

## Test/Build Signals
Build validation comes from `testmode.c`. Runtime validation includes GET_VERSION returning the declared version fields, WMI op version reporting, and large TLV events staying within `ATH_FTM_EVENT_MAX_BUF_LENGTH`.
