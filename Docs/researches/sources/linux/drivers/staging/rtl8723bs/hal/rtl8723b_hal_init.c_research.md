# Research: sources/linux/drivers/staging/rtl8723bs/hal/rtl8723b_hal_init.c

## Purpose
This file contains the chip-common RTL8723B HAL logic used by the SDIO variant: firmware download and 8051 reset, efuse access and parsing, chip-version detection, beacon register setup, rate-mask updates, Tx descriptor construction, C2H event handling, and the large `SetHwReg8723B()`/`GetHwReg8723B()` hardware-variable dispatch layer.

## Important APIs and Data Structures
Public entry points include `rtl8723b_FirmwareDownload()`, `rtl8723b_InitializeFirmwareVars()`, `Hal_GetEfuseDefinition()`, `Hal_EfusePowerSwitch()`, `Hal_ReadEFuse()`, `rtl8723b_read_chip_version()`, `rtl8723b_InitBeaconParameters()`, `rtl8723b_SetBeaconRelatedRegisters()`, `UpdateHalRAMask8723B()`, `rtl8723b_InitLLTTable()`, the `Hal_EfuseParse*8723B()` family, `rtl8723b_update_txdesc()`, `rtl8723b_fill_fake_txdesc()`, `SetHwReg8723B()`, `GetHwReg8723B()`, and `GetHalDefVar8723B()`. The file is centered on `struct adapter`, `struct hal_com_data`, `struct dm_priv`, `struct txdesc_8723b`, `struct tx_desc`, efuse maps, firmware headers, and MLME state structures.

## Control Flow
Firmware loading requests `rtlwifi/rtl8723bs_nic.bin`, copies it, parses the Realtek header, optionally self-resets a RAM-resident 8051 image, enables firmware download, writes the image by pages, polls checksum, disables download mode, then resets the 8051 and waits for `WINTINI_RDY`. Efuse flow powers the loader, selects WiFi or BT banks, reconstructs logical maps from physical packet headers, stores usage counters, and later parses board, power, BT coexistence, channel plan, crystal, thermal, and MAC-related fields. Tx descriptor flow fills a descriptor according to frame tag, security, VCS, HT bandwidth, aggregation, fixed-rate, management ACK-report, and multicast state, then writes the descriptor checksum. Hardware-variable flow switches on HAL variables and writes MAC/WMAC, CAM, beacon, MLME, EDCA, LPS/H2C, efuse, FIFO, reserved-page, and MACID sleep registers.

## Dependencies
The file depends on Linux firmware loading, kernel allocation, SDIO register constants, `drv_types.h`, `rtl8723b_hal.h`, `hal_com_h2c.h`, register definitions from `hal_com_reg.h` and PHY register aliases, the HAL data structure in `hal_data.h`, BT coexistence callbacks, ODM rate/power helpers, efuse helpers, and the generic Realtek xmit/recv/MLME infrastructure.

## Integration Points
`sdio_halinit.c` calls the firmware, PHY, efuse, beacon, and default-value routines during adapter bring-up and information readout. `rtl8723bs_xmit.c` calls `rtl8723b_update_txdesc()` for all transmitted frames. `rtl8723bs_recv.c` and `sdio_ops.c` route C2H/CCX events into the handlers here. Generic HAL dispatchers call `SetHwReg8723B()` and `GetHwReg8723B()` when the SDIO-specific wrapper does not consume a variable.

## Risks
Many paths directly program hardware with magic register values and state-dependent ordering. Firmware download has retry and timeout logic but relies on global fault-injection counters and has a duplicated `ret` declaration in `_FWFreeToGo()` in this source snapshot. Tx descriptor checksum code ORs 16-bit words rather than summing them, matching local code but worth treating as hardware-contract sensitive. Efuse parsing must not overrun logical maps, and BT bank switching must restore bank 0 for later WiFi use. Hardware-variable dispatch can affect live beaconing, receive filters, CAM contents, and power state, so incorrect calls can break association or suspend/resume.

## Test and Build Signals
Build signals include successful compilation against the RTL8723BS headers and firmware-header definitions. Runtime signals include successful `request_firmware()` for `rtlwifi/rtl8723bs_nic.bin`, checksum and `WINTINI_RDY` completion, valid efuse ID parsing or clean autoload-fail defaults, initialized beacon registers, correct Tx descriptor checksums, C2H BT-info delivery to coexistence code, and stable connect, scan, AP, LPS, and CAM operations.
