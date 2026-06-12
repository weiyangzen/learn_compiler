# Research: sources/linux/drivers/staging/rtl8723bs/hal/hal_com.c

## Purpose
Provides common RTL8723BS HAL support shared by the SDIO-specific interface: HAL data allocation, chip/channel/rate helpers, USB-style queue-to-pipe mapping, C2H event reads, hardware variable dispatch, and RF gain offset programming.

## Important APIs/Data Structures
Key entry points are `rtw_hal_data_init`, `rtw_hal_data_deinit`, `hal_com_config_channel_plan`, `HAL_IsLegalChannel`, `MRateToHwRate`, `HwRateToMRate`, `HalSetBrateCfg`, `Hal_MappingOutPipe`, `c2h_evt_read_88xx`, `SetHwReg`, `GetHwReg`, `GetHalDefVar`, `SetHalODMVar`, and `rtw_bb_rf_gain_offset`. The file operates mainly on `struct adapter`, `struct hal_com_data`, `struct dm_odm_t`, `struct dvobj_priv`, `struct sta_info`, and `struct c2h_evt_hdr_88xx`.

## Control Flow
Initialization allocates `hal_com_data` with `vzalloc`; deinitialization frees it. Channel plan selection prefers valid hardware configuration unless hardware disables software override, then applies a valid software plan. Rate helpers map driver MGN rates to descriptor rates and back. C2H reading checks the firmware-owned trigger byte, reads header and payload registers, then clears the event. `SetHwReg` and `GetHwReg` switch on HAL variables and update security registers, ODM support flags, and default values.

## Dependencies
Includes `drv_types.h`, `hal_com_h2c.h`, and `odm_precomp.h`; uses register helpers such as `rtw_read8`, `rtw_write8`, `rtw_write16`, `rtw_hal_set_hwreg`, `PHY_SetRFReg`, and ODM common-info hooks.

## Integration Points
Called through `hal_intf.c` wrappers and chip-specific SDIO functions. It feeds ODM station pointers through `SetHalODMVar`, rate masks through `rtw_hal_update_sta_rate_mask`, and RF calibration state through `rtw_bb_rf_gain_offset`.

## Risks
Most switch defaults only log unsupported variables, so missing hardware variable handling can silently degrade behavior. C2H payload length is trusted from firmware and read into a caller-provided buffer. Queue-to-pipe mapping assumes initialized `RtOutPipe` entries.

## Test/Build Signals
Build coverage should catch missing register and macro definitions. Runtime signals include successful HAL allocation, valid C2H processing, correct basic-rate and RA-mask programming, and absence of unsupported-variable debug messages during normal init.
