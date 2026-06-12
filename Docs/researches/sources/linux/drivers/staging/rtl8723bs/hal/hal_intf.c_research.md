# Research: sources/linux/drivers/staging/rtl8723bs/hal/hal_intf.c

## Purpose
Defines the public HAL interface wrappers used by the rest of the driver, binding generic `rtw_hal_*` calls to RTL8723BS SDIO and RTL8723B PHY/DM implementations.

## Important APIs/Data Structures
Exports wrappers for chip setup, init/deinit, hardware register access, TX/RX private init, management transmit, RA-mask update, BB/RF register access, channel/bandwidth switching, DM watchdogs, C2H handling, MACID sleep/wakeup, and H2C command fill. It passes around `struct adapter`, `struct xmit_frame`, `struct sta_info`, `enum hal_def_variable`, and `enum channel_width`.

## Control Flow
`rtw_hal_init` calls `rtl8723bs_hal_init`; on success it restores operation mode, marks hardware init complete, enables optional notch filtering, restores WEP keys, initializes MLME hardware state, and applies RF gain offset. Most other functions are thin dispatchers. `rtw_hal_mgnt_xmit` updates frame attributes and, when BIP is installed, selects BIP/AES encryption before forwarding to the SDIO transmit path.

## Dependencies
Includes `drv_types.h` and `hal_data.h`. It depends on external RTL8723BS/RTL8723B functions such as `rtl8723bs_hal_init`, `SetHwReg8723BS`, `PHY_QueryBBReg_8723B`, `rtl8723b_HalDmWatchDog`, and `FillH2CCmd8723B`.

## Integration Points
This is the adapter-facing facade for transmit, receive, channel control, dynamic management, firmware command, and C2H event flows. ODM RA updates call back through `rtw_hal_update_ra_mask`.

## Risks
Wrapper behavior can hide chip-specific failures because many paths simply forward return values or ignore void-call errors. MACID sleep/wakeup are hard-disabled if `HAL_DEF_MACID_SLEEP` reports false. Management transmit runs in interrupt context, so added work must remain IRQ-safe.

## Test/Build Signals
A successful build confirms wrapper prototypes match chip-specific functions. Runtime signals are successful `rtw_hal_init`, working management frame transmission, valid BB/RF register access, and regular DM watchdog invocation after `hw_init_completed`.
