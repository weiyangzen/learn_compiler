# Research: sources/linux/drivers/net/wireless/ath/ath5k/Kconfig

## Purpose
This Kconfig file exposes ath5k build options for Atheros 5xxx wireless hardware, including the main driver, debug support, tracing, AHB and PCI bus variants, and certification-only test channels.

## Important APIs/Data Structures
- `config ATH5K` is the main tristate driver option. It depends on `(PCI || ATH25) && MAC80211`, selects `ATH_COMMON`, selects LED support when available, and chooses AHB or PCI support based on `ATH25`.
- `config ATH5K_DEBUG` enables ath5k debug messages and debugfs controls.
- `config ATH5K_TRACER` enables tracepoints when `EVENT_TRACING` is present.
- `config ATH5K_AHB` enables WiSoC/AHB bus support for `ATH25`.
- `config ATH5K_PCI` enables PCI support when not building for `ATH25`.
- `config ATH5K_TEST_CHANNELS` exposes non-standard channels under `CFG80211_CERTIFICATION_ONUS`.

## Control Flow
There is no runtime control flow. The file controls compile-time feature selection and object inclusion through symbols consumed by the ath5k Makefile and source `#ifdef`s.

## Dependencies
- Depends on kernel wireless subsystems `MAC80211` and, for some features, `CFG80211_CERTIFICATION_ONUS`.
- Depends on platform symbols `PCI`, `ATH25`, and `EVENT_TRACING`.
- Selects common ath infrastructure and optional mac80211 LED integration.

## Integration Points
- `ATH5K_AHB` and `ATH5K_PCI` drive conditional object inclusion in the ath5k Makefile.
- `ATH5K_DEBUG` controls compilation of `debug.o` and debug-only code such as ANI counter printing.
- User-visible module naming and help text tie the option to the `ath5k` module.

## Risks
- The automatic `select ATH5K_AHB if ATH25` and `select ATH5K_PCI if !ATH25` split means platform symbol mistakes can build the wrong bus backend.
- Debug and tracer options need matching infrastructure; incomplete configs can expose code paths without useful runtime visibility.
- Test channels are intentionally research/certification-only and should remain gated by certification onus.

## Test/Build Signals
- Build coverage should include `ATH5K=m`, `ATH5K_AHB=y` on `ATH25`, `ATH5K_PCI=y` with PCI, `ATH5K_DEBUG=y`, and `ATH5K_TRACER=y` with event tracing.
- Kconfig validation should confirm `ATH5K` is unavailable without mac80211 and a supported bus.
