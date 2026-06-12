# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mvm/constants.h

## Purpose
This header centralizes MVM policy constants for power save, U-APSD, Bluetooth coexistence, quota, rate scaling, FTM, D3/WoWLAN, TWT, passive scan timeouts, AP/FILS behavior, and EML defaults.

## Important APIs/Data Structures
- Power-save defaults include regular and WoWLAN TX/RX data timeouts, short PS timeouts, snooze interval/window, and low-latency quota percentage.
- U-APSD constants define default queues, misbehaving BSSID list size, and non-aggregation period.
- BT coexistence constants define reduced TX power thresholds, feature toggles, MPLUT register values, and antenna coupling threshold.
- Rate-scaling constants define retry counts, table sizes, success/failure thresholds, aggregation limits, and TPC thresholds.
- FTM constants define responder/initiator defaults, max repetitions, STS/LTF counts, dynamic ACK, and smoothing behavior.
- D3 and scan constants include `IWL_MVM_D3_DEBUG`, 6 GHz passive scan timeouts, minimum beacon interval, and automatic EML enable.

## Control Flow
This file has no executable control flow. Its preprocessor constants are consumed by MVM implementation files at compile time, shaping firmware command defaults, debugfs output, runtime thresholds, and feature enablement.

## Dependencies
- Includes `<linux/ieee80211.h>` for WMM/U-APSD bit definitions.
- Includes `fw-api.h` for firmware-visible constants and types referenced by default values.
- Consumers across MVM assume these macros are available through `mvm.h` or direct includes.

## Integration Points
- Power management code uses PS and snooze constants to build MAC/device power commands.
- `coex.c` uses BT coexistence thresholds and toggles.
- Rate scaling and firmware rate control use retry/table/threshold values.
- FTM responder/initiator code uses measurement and feedback defaults.
- Debugfs surfaces expose or modify behavior whose defaults originate here.

## Risks
- Changing these macros has broad behavioral impact despite no local code changes.
- Unit mismatches are possible: some values are microseconds, some TU, some milliseconds, seconds, percentages, or booleans.
- Feature toggles set to literal `0/1` or `true/false` can silently alter firmware command generation across all devices.
- Some constants encode hardware/firmware constraints and should not be tuned without firmware compatibility checks.

## Test/Build Signals
- Compile-time failures appear if dependent firmware/mac80211 symbols change.
- Runtime validation requires targeted scenarios in power-save, WoWLAN, BT coexistence, rate scaling, FTM, and scanning.
- Regression signals include changed latency/power behavior, aggregation decisions, scan timeout behavior, coexistence TX power changes, and FTM measurement differences.
