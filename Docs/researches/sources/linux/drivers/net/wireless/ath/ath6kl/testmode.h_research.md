# Research: sources/linux/drivers/net/wireless/ath/ath6kl/testmode.h

## Purpose
`testmode.h` declares the ath6kl testmode interface and provides no-op stubs when nl80211 testmode is disabled. It lets the rest of the driver call testmode hooks without scattering preprocessor conditionals.

## Important APIs/Data Structures
- When `CONFIG_NL80211_TESTMODE` is enabled, it declares `ath6kl_tm_rx_event()` and `ath6kl_tm_cmd()`.
- When disabled, `ath6kl_tm_rx_event()` is an inline no-op and `ath6kl_tm_cmd()` returns `0`.
- The header includes `core.h` so callers have `struct ath6kl`, `struct wiphy`, and related type visibility through the ath6kl core header chain.

## Control Flow
There is no runtime control flow beyond compile-time selection. Enabled builds link calls to `testmode.c`. Disabled builds compile out event emission and accept the command hook as a do-nothing success path.

## Dependencies
The header depends on the `CONFIG_NL80211_TESTMODE` Kconfig symbol and ath6kl core declarations. The real implementation depends on cfg80211/netlink/WMI, but this header shields most callers from those direct dependencies.

## Integration Points
- cfg80211 operation setup can refer to `ath6kl_tm_cmd()` regardless of build option.
- WMI event handling can call `ath6kl_tm_rx_event()` even in builds without testmode.
- `testmode.c` provides the real functions under the same signatures.

## Risks
The disabled stub for `ath6kl_tm_cmd()` returns success, so a caller that exposes the hook unexpectedly could appear to accept commands while doing nothing. Signature drift between the header and implementation would break enabled builds. Because the header includes broad core definitions, it inherits any compile-time coupling from `core.h`.

## Test/Build Signals
Build signals include successful compilation with `CONFIG_NL80211_TESTMODE=y` linking to `testmode.c`, and with it disabled using inline stubs. Runtime testmode behavior should only be expected in enabled builds. Disabled builds should show no cfg80211 testmode events or WMI TCMD traffic from these helpers.
