# Research: sources/linux/drivers/net/wireless/intel/iwlegacy/Kconfig

## Purpose

`Kconfig` defines the build-time configuration switches for the iwlegacy wireless drivers. It exposes module choices for Intel 4965AGN and 3945ABG/BG devices, selects shared iwlegacy support, and provides optional debug and debugfs controls.

## Important APIs/Data Structures

- `config IWLEGACY` is an internal tristate selected by device-specific configs. It selects `FW_LOADER`, `LEDS_TRIGGERS`, and `MAC80211_LEDS`.
- `config IWL4965` is the user-visible option for Intel Wireless WiFi 4965AGN. It depends on `PCI`, `MAC80211`, and compatible `LEDS_CLASS` configuration, selects `IWLEGACY`, and builds a module named `iwl4965` when set to module.
- `config IWL3945` mirrors the device option for Intel PRO/Wireless 3945ABG/BG, also selecting `IWLEGACY`.
- `config IWLEGACY_DEBUG` enables full debug tracing and a runtime `debug_level` sysfs control.
- `config IWLEGACY_DEBUGFS` enables debugfs state exposure when `MAC80211_DEBUGFS` is available.

## Control Flow

There is no runtime control flow. Build configuration flows from a selected hardware driver to shared support: selecting `IWL4965` or `IWL3945` selects `IWLEGACY`, which in turn selects firmware loading and LED trigger support. Debug options are grouped under an iwlegacy debugging menu that only appears when `IWLEGACY` is enabled.

The `IWL4965` help text establishes the user-facing firmware requirement: a microcode image must be installed in the firmware directory for the driver to operate.

## Dependencies

The 4965 and 3945 options require PCI and mac80211. LED integration depends on either built-in `LEDS_CLASS` or `LEDS_CLASS=MAC80211`. Debugfs support depends on both `IWLEGACY` and `MAC80211_DEBUGFS`.

The selected `FW_LOADER` dependency aligns with the firmware image declared by the 4965 implementation. LED selections align with driver LED commands and mac80211 LED integration.

## Integration Points

- The Makefile consumes `CONFIG_IWLEGACY`, `CONFIG_IWL4965`, `CONFIG_IWL3945`, and `CONFIG_IWLEGACY_DEBUGFS` to decide which objects to build.
- `CONFIG_IWLEGACY_DEBUG` controls debug-only code such as the 4965 TX failure reason declaration.
- `CONFIG_IWLEGACY_DEBUGFS` controls 4965 and 3945 debug object inclusion and runtime debugfs hooks.
- User selection of `IWL4965=m` produces the `iwl4965` kernel module described in the help text.

## Risks

- LED dependency expression must remain compatible with mac80211 LED support; an incorrect dependency can produce link failures or unavailable LED functionality.
- `IWLEGACY` is not user-visible here, so missing `select IWLEGACY` in a device option would omit shared support.
- Debug options increase module surface and, for full debug, module size and runtime logging volume.
- Firmware location/help text references an older project URL, so operational guidance may be stale even though the build dependency remains valid.

## Test/Build Signals

- `CONFIG_IWL4965=y/m` should build the 4965 driver and shared iwlegacy object set.
- `CONFIG_IWLEGACY_DEBUGFS=y` with `MAC80211_DEBUGFS=y` should include debug objects and expose debugfs files at runtime.
- `CONFIG_IWLEGACY_DEBUG=y` should compile debug paths and expose the documented `debug_level` sysfs entry.
