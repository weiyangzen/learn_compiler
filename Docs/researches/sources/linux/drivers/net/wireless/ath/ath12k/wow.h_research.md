# Research: sources/linux/drivers/net/wireless/ath/ath12k/wow.h

## Purpose
`wow.h` declares ath12k WoWLAN state, pattern-conversion helpers, retry constants, and the public WoW functions used by ath12k PM integration. It also provides no-op stubs when power management is not compiled.

## Important APIs/Data Structures
- `ATH12K_WOW_RETRY_NUM`, `ATH12K_WOW_RETRY_WAIT_MS`, and `ATH12K_WOW_PATTERNS` define firmware suspend retry behavior and the advertised pattern budget.
- `struct ath12k_wow` stores maximum pattern count, the wakeup completion, and the wiphy WoWLAN capability block.
- `struct ath12k_pkt_pattern` carries firmware-ready pattern bytes, bytemask bytes, length, and packet offset.
- `struct rfc1042_hdr` models the LLC/SNAP header used when translating Ethernet patterns to 802.11 native Wi-Fi layout.
- Public PM declarations include `ath12k_wow_init()`, `ath12k_wow_op_suspend()`, `ath12k_wow_op_resume()`, `ath12k_wow_op_set_wakeup()`, `ath12k_wow_enable()`, and `ath12k_wow_wakeup()`.

## Control Flow
The header selects between full function declarations under `CONFIG_PM` and inline no-op implementations for non-PM builds. Runtime sequencing is implemented in `wow.c`, but the header defines the state and prototypes that allow core/mac80211 registration paths to call into WoW support only when available.

## Dependencies
- Relies on WoW pattern constants such as `WOW_MAX_PATTERN_SIZE` from `wmi.h`.
- Uses kernel `struct completion` and cfg80211 `struct wiphy_wowlan_support`.
- Function signatures depend on ath12k core types and mac80211/cfg80211 PM types.

## Integration Points
- Included by ath12k implementation files that initialize device WoW capability or register mac80211 PM callbacks.
- `struct ath12k_wow` is embedded in ath12k runtime state and is updated by `ath12k_wow_init()`.
- `struct ath12k_pkt_pattern` and `struct rfc1042_hdr` are used by `wow.c` pattern conversion before WMI pattern programming.

## Risks
- Stubbed non-PM functions always return success, so callers must ensure feature exposure is also gated correctly when `CONFIG_PM` is absent.
- The pattern buffer sizes are tied directly to firmware constants; changes in `wmi.h` must remain compatible with stack allocations and copy lengths in `wow.c`.
- Retry constants affect suspend latency and reliability; too few retries can fail busy firmware, while too many increase suspend delay.

## Test/Build Signals
- Compile both `CONFIG_PM=y` and `CONFIG_PM=n` configurations to cover real declarations and stubs.
- WoW capability advertisement through wiphy should show the pattern count and adjusted pattern limits initialized from this state.
- Suspend tests should confirm the retry/completion path respects the constants declared here.
