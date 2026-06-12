# Research: sources/linux/drivers/staging/rtl8723bs/include/hal_intf.h

## Purpose
Defines the generic HAL-facing contract used by the rtl8723bs driver core to initialize, stop, configure, and query hardware. It is the main abstraction boundary between common `rtw_*` logic and chip/interface-specific code such as the RTL8723B SDIO implementation.

## Important APIs/Data Structures
Key API groups are lifecycle (`rtw_hal_def_value_init`, `rtw_hal_init`, `rtw_hal_deinit`, `rtw_hal_stop`, `rtw_hal_free_data`), hardware variable access (`rtw_hal_set_hwreg`, `rtw_hal_get_hwreg`, `rtw_hal_set_hwreg_with_buf`), chip discovery (`rtw_hal_chip_configure`, `rtw_hal_read_chip_info`, `rtw_hal_read_chip_version`), interrupt control, TX/RX private initialization, rate-adaptation updates, BB/RF register access, channel/bandwidth changes, dynamic-management watchdogs, C2H handling, and H2C command filling. Important enums include bus/interface bits (`RTW_PCIE`, `RTW_USB`, `RTW_SDIO`, `RTW_GSPI`), the large `HW_VAR_*` selector list, `hal_def_variable`, `hal_odm_variable`, and `hal_intf_ps_func`.

## Control Flow
Common driver code calls the `rtw_hal_*` wrappers after adapter allocation and before network operation. During operation, MLME, TX, RX, power-control, and dynamic-management code pass selector IDs and payload buffers through this interface; the HAL then maps them to 8723B-specific register, firmware, or SDIO actions. The file also exposes direct 8723BS hooks such as `SetHwReg8723BS`, `GetHwReg8723BS`, `GetHalDefVar8723BSDIO`, and `rtl8723b_SetBeaconRelatedRegisters`, showing where generic calls terminate for this chip.

## Dependencies
Relies on common driver types declared elsewhere in the allowed subset: `struct adapter`, `struct xmit_frame`, `struct sta_info`, and `enum channel_width`. It uses bit macros such as `BIT28` through `BIT31` and accesses `adapter->eeprompriv` via helper macros.

## Integration Points
Integrates with PHY register access through `PHY_QueryBBReg`, `PHY_SetBBReg`, `PHY_QueryRFReg`, and `PHY_SetRFReg` macros; with EFUSE through `Hal_EfusePowerSwitch`; with MLME beacon timing; with firmware command paths through `rtw_hal_fill_h2c_cmd`; and with C2H event dispatch through `rtw_hal_c2h_*`.

## Risks
Most APIs use untyped `u8 variable` selectors and `u8 *` or `void *` payloads, so caller/HAL disagreement can silently corrupt hardware state. The hardware-variable enum is broad and central, making additions ABI-like inside the driver. Register accessors expose raw BB/RF access, so invalid masks or paths can destabilize the chip.

## Test/Build Signals
Build signals are primarily compile/link coverage: all declared chip hooks must be implemented and visible to the rtl8723bs build. Runtime signals include successful HAL init/deinit, interrupt enable/disable, scan/join channel changes, BB/RF register reads, and successful C2H/H2C traffic. No self-contained tests are declared in this header.
