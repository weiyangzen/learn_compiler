# Research: sources/linux/drivers/net/wireless/ath/ath6kl/testmode.c

## Purpose
`testmode.c` implements nl80211 testmode command and event handling for ath6kl test command firmware paths. It lets userspace send opaque TCMD payloads to firmware through WMI and receive opaque TCMD events back through cfg80211 testmode.

## Important APIs/Data Structures
- `enum ath6kl_tm_attr` defines netlink attributes for command ID and binary data.
- `enum ath6kl_tm_cmd` currently supports `ATH6KL_TM_CMD_TCMD`; `ATH6KL_TM_CMD_RX_REPORT` is retained but unsupported.
- `ath6kl_tm_policy[]` validates `NLA_U32` command IDs and binary payloads up to `ATH6KL_TM_DATA_MAX_LEN`.
- `ath6kl_tm_rx_event()` builds cfg80211 testmode event skbs with command and data attributes.
- `ath6kl_tm_cmd()` parses userspace testmode requests and dispatches TCMD payloads via `ath6kl_wmi_test_cmd()`.

## Control Flow
Incoming testmode commands are parsed with `nla_parse_deprecated()`. Missing command or data attributes return `-EINVAL`. A TCMD command extracts the binary payload and forwards it to WMI, returning success without waiting for firmware completion. Unsupported command IDs return `-EOPNOTSUPP`. Firmware-to-host testmode data takes the reverse path: allocate an event skb, attach command/data attributes, emit with `cfg80211_testmode_event()`, and free on netlink attribute failure.

## Dependencies
This file depends on `testmode.h`, ath6kl debug logging, netlink attributes, cfg80211 testmode APIs, and the WMI test command function. It is only meaningful when `CONFIG_NL80211_TESTMODE` includes the real declarations from `testmode.h`.

## Integration Points
- `init.c` testmode firmware selection sets `TESTMODE` when test firmware is requested.
- WMI event handling calls `ath6kl_tm_rx_event()` to forward firmware test responses.
- cfg80211 ops call `ath6kl_tm_cmd()` when userspace issues nl80211 testmode commands.

## Risks
The payload is opaque to the driver, so correctness depends on firmware/userspace agreement. `ath6kl_tm_cmd()` ignores the return value from `ath6kl_wmi_test_cmd()`, so send failures are not reflected to userspace. Event allocation uses `GFP_KERNEL`; callers must be in a sleepable context. Oversized payloads are rejected by policy, but malformed TCMD internals are not validated.

## Test/Build Signals
Build signals require `CONFIG_NL80211_TESTMODE` and cfg80211 testmode support. Runtime signals include successful netlink policy parsing, WMI TCMD command transmission, and cfg80211 testmode events with command/data attributes. Failure signals include `-EINVAL` for missing attributes, `-EOPNOTSUPP` for unsupported commands, allocation warnings in `ath6kl_tm_rx_event()`, and `nla_put` warnings.
