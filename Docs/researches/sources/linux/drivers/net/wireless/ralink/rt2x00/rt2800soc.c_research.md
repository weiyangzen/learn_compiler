# Research: sources/linux/drivers/net/wireless/ralink/rt2x00/rt2800soc.c

## Purpose
`rt2800soc.c` binds RT2800 MMIO/common logic to Ralink WiSoC platform devices. It handles platform resource mapping, optional clock retrieval, EEPROM allocation/loading, operation table registration, platform PM, and device-tree matching.

## Important APIs/Data Structures
Key functions include `rt2800soc_hwcrypt_disabled()`, `rt2800soc_disable_radio()`, `rt2800soc_set_device_state()`, `rt2800soc_read_eeprom()`, firmware stub callbacks, PM suspend/resume callbacks, `rt2x00soc_probe()`, `rt2800soc_probe()`, and `rt2800soc_remove()`. Static operation tables include `rt2800soc_mac80211_ops`, `rt2800soc_rt2800_ops`, `rt2800soc_rt2x00_ops`, and `rt2800soc_ops`.

## Control Flow
Platform probe maps MMIO resources, fetches IRQ and optional clock, allocates EEPROM/RF storage, allocates `ieee80211_hw`, fills `rt2x00_dev`, marks chip interface as SoC, and calls `rt2x00lib_probe_dev()`. EEPROM read first tries nvmem and otherwise maps the fixed `0x1F040000` EEPROM window. Radio-on uses `rt2800mmio_enable_radio()`. Radio-off calls common RT2800 disable, clears power pins, and handles an RT3883 TX pin exception. Sleep/standby/deep-sleep states are accepted as no-ops.

## Dependencies
The file depends on Linux platform device, OF matching, optional clocks, MMIO helpers, RT2800 common code, and generic rt2x00 lifecycle. It has no real firmware path; firmware callbacks warn if invoked.

## Integration Points
The driver registers as a platform driver named `rt2800_wmac` and matches `ralink,rt2880-wifi`. It shares the same MMIO queue/interrupt code as PCI through `rt2800mmio` and the same mac80211 operation surface as other RT2800 buses.

## Risks
The fallback EEPROM physical address is platform-specific and can be wrong for unsupported SoCs. Firmware callbacks are stubs, so any capability setup that incorrectly requires firmware will warn and produce misleading success. Radio-off pin handling is chip-specific. Probe owns `ieee80211_hw` allocation directly, so error paths must free it without managed cleanup.

## Test/Build Signals
Build with the SoC driver config and OF support. Runtime signals include platform resource mapping, IRQ acquisition, nvmem or fixed-window EEPROM read, successful `rt2x00lib_probe_dev()`, mac80211 hardware registration, radio enable via MMIO queues, and suspend/resume calling generic rt2x00 handlers when PM is enabled.
