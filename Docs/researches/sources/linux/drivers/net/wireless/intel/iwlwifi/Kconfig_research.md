# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/Kconfig

## Purpose
This Kconfig file defines the build-time configuration surface for the modern Intel `iwlwifi` driver, its DVM/MVM/MLD op modes, debug/tracing options, KUnit tests, LED support, and the optional Intel MEI-over-WLAN module.

## Important APIs/Data Structures
- `config IWLWIFI` is the top-level tristate driver option. It depends on PCI, I/O memory, cfg80211, and compatibility with `IWLMEI`, and selects firmware loading.
- `config IWLDVM`, `config IWLMVM`, and `config IWLMLD` select firmware/op-mode support families that make the top-level driver useful.
- `config IWLWIFI_OPMODE_MODULAR` tracks whether op modes or tests are modular.
- Debug options are `IWLWIFI_DEBUG`, `IWLWIFI_DEBUGFS`, and `IWLWIFI_DEVICE_TRACING`.
- `config IWLWIFI_LEDS` connects LED class/mac80211 LED support to the op modes.
- `config IWLWIFI_KUNIT_TESTS` enables iwlwifi KUnit test objects.
- `config IWLMEI` defines a separate Intel Management Engine communication module, currently dependent on `BROKEN`.

## Control Flow
There is no runtime control flow. Kconfig evaluation controls which objects are compiled by the adjacent Makefiles and which feature paths are visible to C preprocessor conditionals.

## Dependencies
- Kernel subsystems: PCI, HAS_IOMEM, CFG80211, MAC80211, PTP optional clock support, LEDS_CLASS, MAC80211_LEDS, EVENT_TRACING, KUNIT, INTEL_MEI, and PM.
- The op-mode symbols feed `iwlwifi/Makefile`, `dvm/Makefile`, and other subdirectory builds.

## Integration Points
- `IWLWIFI` builds the common driver module.
- `IWLDVM`, `IWLMVM`, and `IWLMLD` enable subdirectories and configuration object groups in `iwlwifi/Makefile`.
- Debug and tracing symbols select debugfs files, ftrace devtrace objects, and additional debug code.
- The warning comment documents that `IWLWIFI` alone is not enough without one op mode.

## Risks
- Invalid combinations can compile a common driver with no usable op mode, which the file warns about.
- Debug/tracing options can change module size and runtime overhead.
- `IWLMEI` is marked `BROKEN`; enabling or depending on it requires care because the help text notes platform compatibility risks.
- LED support is gated by exact LED class/mac80211 relationships; missing dependencies can silently omit LED behavior.

## Test/Build Signals
- Build matrix should cover `IWLWIFI=m/y` with `IWLDVM`, `IWLMVM`, and `IWLMLD` independently and together.
- Debug coverage should include `IWLWIFI_DEBUGFS`, `IWLWIFI_DEBUG`, and `IWLWIFI_DEVICE_TRACING`.
- KUnit signal comes from `IWLWIFI_KUNIT_TESTS` with `KUNIT` enabled.
