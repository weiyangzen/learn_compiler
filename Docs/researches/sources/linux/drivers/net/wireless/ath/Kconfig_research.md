# Research: sources/linux/drivers/net/wireless/ath/Kconfig

## Purpose
This Kconfig file defines the Atheros/Qualcomm wireless vendor menu, common ath support options, regulatory test options, and inclusion points for individual ath-family drivers.

## Important APIs/Data Structures
- `config ATH_COMMON` provides the common ath support module selected by individual drivers.
- `config WLAN_VENDOR_ATH` controls whether ath-family driver choices are visible.
- `config ATH_DEBUG` and `config ATH_TRACEPOINTS` enable common debugging and tracing features.
- `config ATH_REG_DYNAMIC_USER_REG_HINTS` and `config ATH_REG_DYNAMIC_USER_CERT_TESTING` gate certification-sensitive regulatory behavior.
- `source` statements include ath5k, ath9k, carl9170, ath6kl, ar5523, wil6210, ath10k, wcn36xx, ath11k, and ath12k configuration files.

## Control Flow
There is no runtime control flow. Kconfig evaluation first exposes the vendor menu, then conditionally exposes common debug/regulatory options and per-driver submenus when `WLAN_VENDOR_ATH` is enabled.

## Dependencies
- `ATH_TRACEPOINTS` depends on both `ATH_DEBUG` and `EVENT_TRACING`.
- Dynamic regulatory hints and certification testing depend on `CFG80211_CERTIFICATION_ONUS`.
- Individual sourced driver Kconfigs define their own dependencies and may select `ATH_COMMON`.

## Integration Points
- `drivers/net/wireless/ath/Makefile` consumes symbols produced here and by sourced files.
- Common debug and trace symbols affect compilation of `debug.o` and `trace.o`.
- Regulatory options influence shared ath regulatory behavior in common code.

## Risks
- Disabling `WLAN_VENDOR_ATH` hides driver choices without directly disabling already-selected symbols elsewhere.
- Regulatory testing symbols are intentionally guarded; enabling them outside certification contexts can produce nonstandard regulatory behavior.
- The vendor Kconfig is a high-level inclusion hub, so missing a `source` line disconnects a whole driver family from configuration.

## Test/Build Signals
- Useful signals include `menuconfig` visibility checks and allmodconfig/allyesconfig builds that traverse each sourced Kconfig.
- Trace/debug builds should verify that `ATH_DEBUG` and `ATH_TRACEPOINTS` dependency combinations compile cleanly.
