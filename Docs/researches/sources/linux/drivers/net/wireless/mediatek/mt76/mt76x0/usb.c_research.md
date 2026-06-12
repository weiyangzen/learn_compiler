# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt76x0/usb.c

## Purpose
USB bus entry point for MT76x0U devices. It declares supported USB IDs, allocates the mt76/mt76x02 device, initializes USB transport, powers the chip, registers mac80211 operations, and handles disconnect plus suspend/resume.

## Important APIs/Data Structures
Key objects are `mt76x0_device_table`, the `mt76x0u_ops` mac80211 operations table, and the probe-local `mt76_driver_ops`. Important functions include `mt76x0u_probe`, `mt76x0u_register_device`, `mt76x0u_init_hardware`, `mt76x0u_start`, `mt76x0u_stop`, suspend/resume callbacks, and `mt76x0_init_usb_dma`.

## Control Flow
Probe allocates `struct mt76x02_dev`, applies the Archer T1U no-2GHz quirk, resets USB, initializes mt76 USB and MCU hooks, checks ASIC identity, warns if eFUSE is absent, then registers the device. Start enables the MAC, performs PHY calibration, schedules MAC/calibration work, and marks the PHY running. Stop cancels work, stops USB TX, disables beacon handling, polls TX/RX DMA idle, and stops the MAC.

## Dependencies
Depends on Linux USB core, module infrastructure, mac80211 callbacks, the mt76 USB layer, mt76x0 chip/PHY helpers, shared mt76x02 TX/RX/key/beacon helpers, and firmware names exported by the mt76x0 headers.

## Integration Points
This file binds the USB device table to `module_usb_driver`, publishes firmware requirements via `MODULE_FIRMWARE`, and connects mt76x0-specific channel/SAR hooks to shared mt76x02 operations used by mac80211 and mt76 queues.

## Risks
Hardware sequencing is timing-sensitive: hot reboot requires chip-off before MCU init, DMA busy polling can time out, and incorrect USB aggregation or beacon cleanup can leave URBs or DMA active. The no-2GHz quirk is keyed by `driver_info`, so ID-table mistakes affect regulatory/channel exposure.

## Test/Build Signals
Builds when the MT76x0 USB module includes USB, mac80211, mt76 USB, and mt76x02 symbols. Runtime signals are ASIC/MAC revision logs, eFUSE warning, firmware registration, and warnings for TX/RX DMA not stopping. Exercise probe/remove and suspend/resume with actual USB devices.
