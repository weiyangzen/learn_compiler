# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mld/constants.h

## Purpose
This header centralizes MLD tuning constants for beacon loss, power save, scan behavior, MLO/EMLSR thresholds, FTM defaults, and advertised capability sizes.

## Important APIs/data structures
There are no functions or structures. Important macros include missed beacon thresholds, PS/UAPSD timeouts, snooze/heavy traffic thresholds, scan passive timeout constants, listen interval, RSSI thresholds per channel width, EMLSR throughput/channel-load thresholds, FTM initiator defaults, and extended capability sizes.

## Control flow
The file has no runtime flow. Its macros are compiled into policy decisions across MLD subsystems.

## Dependencies
It uses basic kernel constants such as `HZ`, `USEC_PER_MSEC`, and FTM enum values like `IWL_TOF_ALGO_TYPE_MAX_LIKE` through the include environment of consumers.

## Integration points
The constants are consumed by power management, scan, MLO/EMLSR, connection monitoring, FTM initiator setup, and capability-advertising code. In this work item, `ftm-initiator.c` directly uses the FTM constants and `ap.c` checks `IWL_MLD_NON_TRANSMITTING_AP`.

## Risks
`IWL_MLD_PS_SNOOZE_INTERVAL` is defined twice with the same value, which is harmless for C preprocessing only if identical but still noisy and fragile. These constants encode behavior without runtime configurability, so regressions can be subtle. Unit mismatch is possible because some values are microseconds, some TUs, some seconds, and some percentages.

## Test/build signals
Build should not warn about macro redefinition if definitions stay identical, but stricter builds may flag it. Runtime validation comes from power-save timing, beacon-loss behavior, scan dwell/passive timeouts, EMLSR entry/exit behavior, and FTM request parameters matching firmware expectations.
