# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt76x2/usb_mac.c

## Purpose
This file contains MT76x2U-specific MAC reset, XTAL/FCE fixup, and MAC stop sequencing. It programs USB/MAC packet buffer defaults, timing, coexistence, crystal trim, and ensures TX/RX DMA and MAC engines quiesce before channel changes or teardown.

## Important APIs/data structures
- `mt76x2u_mac_fixup_xtal()` derives crystal trim from EEPROM fields `MT_EE_XTAL_TRIM_1/2`, writes XO control registers, adjusts SIFS/slot delay, disables FCE MPDU-length stuffing, and handles XTAL option-specific `MT_XO_CTRL7`.
- `mt76x2u_mac_reset()` resets WPDMA, initializes PBF, applies common MAC init values, WMM, max length, CCA, TX ALC, and XTAL fixups.
- `mt76x2u_mac_stop()` disables retry limit temporarily, turns off ED CCA/TX40 holder bits, waits for USB TX/RX DMA and MAC idle, disables TX/RX, optionally pulses BBP resets, drains page counts, and restores RTS configuration.

## Control flow
MAC reset writes a fixed block of MAC/PBF/WMM/default registers and then applies crystal trim. MAC stop first exits early if the device is removed, saves RTS config, disables traffic-related features, polls USB TX DMA and TX page counts, disables MAC TX/RX, polls MAC status and BBP idle, performs BBP reset pulses if needed, waits for RX page counts and MAC RX stop, then waits for USB RX DMA idle and restores RTS config.

## Dependencies
It includes `mt76x2u.h` and `eeprom.h`. It uses EEPROM helpers, mt76 register helpers, MT76x02 common MAC init (`mt76_write_mac_initvals`), and ASIC helpers such as `is_mt7612()`.

## Integration points
`mt76x2u_init_hardware()` calls `mt76x2u_mac_reset()` and later `mt76x2u_mac_stop()`. Channel switching and calibration paths stop/resume the MAC around PHY/MCU operations. `usb_init.c` and `usb_main.c` use the stop helper for hardware stop and channel changes.

## Risks
The stop path has long polling loops and depends on undocumented page-count registers; incorrect waits can hang shutdown or leave DMA active. Failing to restore RTS config after stop changes retry behavior. XTAL trim fallback treats invalid EEPROM bytes as defaults; wrong trim can cause timing/frequency issues.

## Test/build signals
Build coverage comes from MT76x2U object linkage. Runtime signals include clean channel changes, no `MAC RX failed to stop` warnings, stable packet timing after reset, successful TX/RX after `mt76x02u_mac_start()`, and no DMA-busy loops during stop/remove.
