# Research: sources/linux/drivers/net/wireless/ralink/rt2x00/rt2800lib.h

## Purpose
`rt2800lib.h` is the shared contract for RT2800-family Ralink wireless devices. It defines RT2800-private driver state, bus operation callbacks, and the public helper API used by PCI, SoC, USB, and MMIO glue to call common RT2800 logic.

## Important APIs/Data Structures
`struct rt2800_drv_data` stores calibration values, BBP snapshots, TX mixer gain, AMPDU counters, TBTT adjustment state, and WCID-to-station mappings. `struct rt2800_ops` abstracts register access, EEPROM access, firmware writing, queue TXWI placement, DMA completion indexing, and hardware crypto policy. Inline wrappers such as `rt2800_register_read()`, `rt2800_regbusy_read()`, `rt2800_read_eeprom()`, and `rt2800_drv_get_txwi()` dispatch through `rt2x00dev->ops->drv`. The header also exposes common RT2800 entry points for firmware, TX/RX descriptor processing, beacon handling, key programming, station WCID handling, filtering, ERP/antenna/config changes, link tuning, calibrations, EEPROM/efuse/nvmem, survey data, WPDMA, and pre-reset handling.

## Control Flow
Bus drivers populate `struct rt2800_ops` and attach it through `struct rt2x00_ops.drv`. Common RT2800 code can then call the inline wrappers without knowing whether register access is MMIO or USB control-message based. Probe/config/runtime paths flow from mac80211 or rt2x00lib into RT2800 common functions, which call back into these transport operations when device I/O is required.

## Dependencies
The header depends on `struct rt2x00_dev`, queue types, crypto descriptors, mac80211 station/key/survey types, and RT2800 register definitions from nearby headers. It is included by bus-specific files such as `rt2800pci.c`, `rt2800soc.c`, `rt2800usb.c`, and `rt2800mmio.c`.

## Integration Points
The key integration point is the `rt2x00_ops.drv` pointer, cast to `const struct rt2800_ops`. `rt2800_rt2x00debug` connects RT2800 register callbacks to generic debugfs. WCID constants and `rt2800_drv_data` connect station/key management with mac80211 `sta_add`/`sta_remove` and key configuration callbacks.

## Risks
The inline dispatch assumes every RT2800 bus driver fills all required callbacks correctly. A missing or mismatched callback would fail at runtime rather than compile time. WCID sizing and reserved entry constants are hardware-sensitive; off-by-one mistakes can corrupt shared key, pairwise key, or beacon memory. The header exposes many cross-module contracts, so signature changes have broad blast radius.

## Test/Build Signals
Useful build signals are successful compilation of `rt2800pci`, `rt2800usb`, `rt2800soc`, and `rt2800mmio` with the common RT2800 library. Runtime signals include firmware load, EEPROM read, WCID allocation, hardware crypto setup, TX status completion, beacon updates, and debugfs register access working across all supported buses.
