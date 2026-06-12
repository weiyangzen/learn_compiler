# Research: sources/linux/drivers/net/wireless/broadcom/b43legacy/Kconfig

## Purpose
This Kconfig file exposes the b43legacy mac80211 driver and its optional build features. It describes supported legacy Broadcom devices, firmware expectations, PCI/PCICORE auto-selection, LED and hardware RNG support, debug support, and the selectable DMA/PIO transfer mode.

## Important APIs and Data Structures
- `config B43LEGACY` is the main tristate driver symbol.
- Auto-select helper symbols are `B43LEGACY_PCI_AUTOSELECT` and `B43LEGACY_PCICORE_AUTOSELECT`.
- Feature symbols include `B43LEGACY_LEDS`, `B43LEGACY_HWRNG`, `B43LEGACY_DEBUG`, `B43LEGACY_DMA`, and `B43LEGACY_PIO`.
- The transfer-mode choice selects one of `B43LEGACY_DMA_AND_PIO_MODE`, `B43LEGACY_DMA_MODE`, or `B43LEGACY_PIO_MODE`.

## Control Flow
Kconfig dependency flow starts with `B43LEGACY`, which depends on SSB availability, mac80211, and DMA support. If eligible, PCI host and PCICORE support are auto-selected. LED and HWRNG support default on only when the corresponding kernel subsystems can be linked with the driver. The transfer-mode choice selects the internal `B43LEGACY_DMA` and/or `B43LEGACY_PIO` symbols that drive object inclusion in the Makefile and conditional code in headers.

## Dependencies
The main driver depends on `SSB_POSSIBLE`, `MAC80211`, and `HAS_DMA`, and selects `SSB` and `FW_LOADER`. Optional features depend on `MAC80211_LEDS`, `LEDS_CLASS`, `HW_RANDOM`, `SSB_PCIHOST_POSSIBLE`, and `SSB_DRIVER_PCICORE_POSSIBLE`.

## Integration Points
The selected symbols gate object compilation in `b43legacy/Makefile` and conditional implementations in `debugfs.h`, `dma.h`, and `leds.h`. The transfer-mode choice controls the runtime meaning of `b43legacy_using_pio()` and whether `main.c` can expose the `pio` module parameter.

## Risks
The driver is for V3 firmware and legacy hardware only; enabling it for unsupported hardware would fail later in probing or firmware upload. Choosing PIO-only can produce slow transfers and may fail on devices without PIO support. Disabling debug support removes debugfs observability that is useful for an old hardware driver.

## Test/Build Signals
Expected build signals are `CONFIG_B43LEGACY=m` or `y` producing the `b43legacy` module, with `dma.o`, `pio.o`, `leds.o`, and `debugfs.o` included according to selected symbols. Configuration should also pull in SSB and firmware-loader dependencies without unresolved symbols.
