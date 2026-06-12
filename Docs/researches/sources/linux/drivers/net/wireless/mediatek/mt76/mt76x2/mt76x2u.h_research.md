# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt76x2/mt76x2u.h

## Purpose
MT76x2 USB-specific header. It declares USB variant constants and interfaces for registration, hardware init/cleanup, MAC/PHY/MCU operations, queue management, and USB DMA header formatting.

## Important APIs/Data Structures
Important items are `MT7612U_EEPROM_SIZE`, USB aggregation limit/timeout constants, `mt76x2u_ops`, and prototypes such as `mt76x2u_register_device`, `mt76x2u_init_hardware`, `mt76x2u_mac_reset`, `mt76x2u_phy_set_channel`, `mt76x2u_mcu_init`, and queue helpers.

## Control Flow
No implementation flow in this header. It defines how the USB-specific mt76x2 files, which are outside this work item except for shared dependencies, connect to the common mt76x2 and mt76x02 USB layers.

## Dependencies
Depends on Linux device types, common `mt76x2.h`, and MT76x2 MCU definitions.

## Integration Points
Selected by the Makefile when `CONFIG_MT76x2U` is enabled. It complements `mt76x02_usb.h` with chip-family-specific USB entry points.

## Risks
Prototype drift can break USB-only builds while PCIe still compiles. Aggregation constants affect USB throughput/latency and must match hardware/firmware behavior.

## Test/Build Signals
Build signal is successful MT76x2U module compilation. Runtime evidence would be USB probe, firmware init, queue allocation, and channel calibration on MT7612U devices.
