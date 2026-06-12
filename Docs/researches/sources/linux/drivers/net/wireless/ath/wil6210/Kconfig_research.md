# Research: sources/linux/drivers/net/wireless/ath/wil6210/Kconfig

## Purpose
`Kconfig` declares build-time configuration options for the wil6210 60 GHz Wi-Fi driver and its optional interrupt, tracing, and debugfs features.

## Important APIs and Data Structures
- `config WIL6210` is the main tristate driver option for Wilocity/Qualcomm 60 GHz IEEE 802.11ad hardware.
- `config WIL6210_ISR_COR` controls clear-on-read interrupt status register mode.
- `config WIL6210_TRACING` enables tracepoint support when event tracing is available.
- `config WIL6210_DEBUGFS` enables debugfs support when debugfs is available.

## Control Flow
- Selecting `WIL6210` includes the driver in the kernel build as built-in or module, subject to `CFG80211` and `PCI`.
- `WIL6210` selects `WANT_DEV_COREDUMP` and `CRC32`, so those dependencies become available to the driver.
- Optional symbols affect object inclusion in the Makefile and conditional code compiled in other wil6210 sources.

## Dependencies
- Main driver depends on `CFG80211` and `PCI`.
- Tracing depends on `EVENT_TRACING`.
- Debugfs depends on `DEBUG_FS`.
- ISR COR depends on the main `WIL6210` symbol.

## Integration Points
- `Makefile` consumes `CONFIG_WIL6210`, `CONFIG_WIL6210_DEBUGFS`, and `CONFIG_WIL6210_TRACING` to include objects.
- Source files can use these symbols for conditional compilation and behavior selection.
- The help text documents the resulting module name as `wil6210`.

## Risks
- Default-enabled debugfs can expose diagnostic surfaces in builds where debugfs is available.
- Disabling COR for interrupt debugging changes ISR register semantics and may affect production interrupt behavior.
- Missing `CFG80211` or `PCI` prevents the driver from being selected at all.

## Test and Build Signals
- Build matrix should cover module and built-in forms of `WIL6210`.
- Optional builds should cover tracing on/off and debugfs on/off.
- Interrupt debugging scenarios should validate both COR and W1C ISR modes if the option is changed from its default.
