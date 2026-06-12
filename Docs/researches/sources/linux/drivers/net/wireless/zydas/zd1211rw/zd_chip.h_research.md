# Research: sources/linux/drivers/net/wireless/zydas/zd1211rw/zd_chip.h

## Purpose
`zd_chip.h` is the central hardware contract for the ZD1211RW driver. It defines the ZD1211/ZD1211B control-register map, EEPROM layout, firmware-register offsets, constants for interrupts/rates/beacons/encryption, the `struct zd_chip` state container, and inline helpers used by the MAC, RF, and USB layers.

## Important APIs and Data Structures
The key data structure is `struct zd_chip`, which embeds `struct zd_usb usb`, `struct zd_rf rf`, a `mutex`, firmware register base, EEPROM calibration arrays, PA/RF feature bits, and LED capability state. Important supporting types include `struct zd_ioreq16`, `struct zd_ioreq32`, `enum led_status`, and `struct zd_mc_hash`. The header declares the main chip APIs for init/clear, firmware MAC reads, register access, channel/radio control, interrupt and RX/TX enablement, encryption/basic-rate access, PHY register locking, multicast hash programming, beacon interval handling, and TSF reads.

## Control Flow
The header's inline helpers establish expected call patterns. 16-bit chip register I/O delegates to `zd_usb_ioread16v()` and `zd_usb_iowrite16v()`. 32-bit I/O is split into high/low 16-bit operations by `zd_chip.c`. RF writes delegate to `zd_usb_rfwrite()`. Channel reads can be lockless through `_zd_chip_get_channel()` only where the caller accepts current cached RF state; public `zd_chip_get_channel()` takes the mutex.

## Dependencies
It includes `net/mac80211.h`, `zd_rf.h`, and `zd_usb.h`, making it the join point between mac80211 objects, RF operations, and USB transport. Register constants are used across `zd_chip.c`, `zd_mac.c`, and all RF implementation files.

## Integration Points
`zd_mac.h` embeds `struct zd_chip` inside `struct zd_mac` and uses conversion helpers. RF-specific files require the CR and EEPROM constants for PHY/RF initialization tables. `zd_usb.h` depends on `zd_addr_t`, and `zd_chip.h` depends back on USB structures, so include ordering and guards matter.

## Risks
The register map is large and mostly magic-number based; incorrect constants can silently corrupt PHY/MAC configuration. `zd_mc_add_addr()` hashes multicast addresses using the upper bits of the final address byte, matching comments around the group hash registers; changing it would alter filtering. Inline wrappers assume the chip mutex is held for `_locked` variants, but that is only asserted in debug builds.

## Test/Build Signals
Build signals include successful compilation of every ZD1211RW translation unit that includes this header and no incomplete-type or include-cycle failures. Runtime signals include correct control-register access, valid firmware register base reads, expected multicast hash behavior, and channel/radio operations remaining synchronized with `chip->rf.channel`.
