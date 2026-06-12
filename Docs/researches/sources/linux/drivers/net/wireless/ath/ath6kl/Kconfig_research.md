# Research: sources/linux/drivers/net/wireless/ath/ath6kl/Kconfig

## Purpose
This Kconfig file defines build-time configuration options for the ath6kl Atheros AR6003/AR6004 wireless driver family, including core, SDIO, USB, debug, tracing, and regulatory-domain support.

## Important APIs/Data Structures
- `config ATH6KL` is the tristate core module option and depends on `CFG80211`.
- `config ATH6KL_SDIO` builds SDIO bus support and depends on `ATH6KL` and `MMC`.
- `config ATH6KL_USB` builds USB bus support and depends on `ATH6KL` and `USB`.
- `config ATH6KL_DEBUG` enables debug messages and debugfs integration.
- `config ATH6KL_TRACING` enables event tracing and depends on `EVENT_TRACING`.
- `config ATH6KL_REGDOMAIN` enables firmware regdomain changes and depends on `CFG80211_CERTIFICATION_ONUS`.

## Control Flow
Kconfig has declarative build flow. Selecting the core option permits the shared ath6kl module to build; selecting SDIO or USB adds the corresponding bus modules. Debug, tracing, and regdomain options gate conditional object files and conditional code elsewhere in the driver.

## Dependencies
The options depend on Linux wireless cfg80211, MMC for SDIO, USB for USB devices, event tracing for tracepoints, and certification-onus regulatory support for firmware regdomain manipulation.

## Integration Points
- Consumed by the ath6kl `Makefile` to decide which objects and modules are built.
- Controls conditional code compiled in the driver, including debugfs/debug masks, tracing, and cfg80211 regulatory notifier behavior.
- Exposes module names expected by users: `ath6kl_core`, `ath6kl_sdio`, and `ath6kl_usb`.

## Risks
- Bus support is separate from the core option; enabling only `ATH6KL` does not create usable hardware support without SDIO or USB.
- Regdomain support is intentionally gated by certification-onus because firmware regulatory changes have compliance implications.
- Debug/tracing options increase observability but may add code size and runtime overhead.
- Help text explicitly excludes AR6001/AR6002, so enabling this driver for those chipsets would be a configuration mismatch.

## Test/Build Signals
- Build matrix should cover core-only, SDIO, USB, debug, tracing, and regdomain combinations.
- `ATH6KL_TRACING` should only be selectable with `EVENT_TRACING`.
- Runtime module availability should match selected tristates: `ath6kl_core`, `ath6kl_sdio`, and/or `ath6kl_usb`.
