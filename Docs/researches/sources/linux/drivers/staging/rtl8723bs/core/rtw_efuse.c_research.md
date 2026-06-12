# Research: sources/linux/drivers/staging/rtl8723bs/core/rtw_efuse.c

## Purpose

`rtw_efuse.c` provides EFUSE read and shadow-map helpers for the RTL8723BS driver. It reads hardware EFUSE bytes through control registers, loads the full EFUSE map through HAL helpers, and exposes typed reads from the cached `efuse_eeprom_data` shadow buffer used by EEPROM/EFUSE configuration code.

## Important APIs and Data Structures

- `Efuse_CalculateWordCnts(u8 word_en)` counts enabled two-byte words from the four low bits of an EFUSE word-enable mask, where a cleared bit means the word is enabled.
- `EFUSE_Read1Byte(struct adapter *Adapter, u16 Address)` reads one byte from real EFUSE after checking the EFUSE real content length.
- `efuse_OneByteRead(struct adapter *padapter, u16 addr, u8 *data)` performs a similar register-level one-byte read and reports success/failure through both return value and output byte.
- `EFUSE_ShadowMapUpdate(struct adapter *padapter, u8 efuseType)` fills `struct eeprom_priv::efuse_eeprom_data` from hardware or with `0xff` on autoload failure.
- `EFUSE_ShadowRead(struct adapter *padapter, u8 Type, u16 Offset, u32 *Value)` dispatches cached one-, two-, or four-byte reads.
- `struct eeprom_priv` is reached through `GET_EEPROM_EFUSE_PRIV(padapter)` and stores `autoload_fail_flag` plus the shadow EFUSE data.

## Control Flow

Direct EFUSE reads program `EFUSE_CTRL + 1` and `EFUSE_CTRL + 2` with the target address, clear the read trigger bit in `EFUSE_CTRL + 3`, poll for the ready bit, and read the resulting byte from `EFUSE_CTRL`. `EFUSE_Read1Byte` first asks HAL for `TYPE_EFUSE_REAL_CONTENT_LEN` and returns `0xff` for out-of-range addresses. `efuse_OneByteRead` additionally clears BIT11 in register `0x34` for EFUSE programming-enable handling, waits up to 1000 one-millisecond polling iterations, and treats reads that finish before the threshold as success.

The full shadow update path powers EFUSE on with `Hal_EfusePowerSwitch`, asks HAL for `TYPE_EFUSE_MAP_LEN`, calls `Hal_ReadEFuse`, and powers EFUSE off. `EFUSE_ShadowMapUpdate` uses that path unless autoload failed, in which case it fills the shadow map with `0xff`.

Typed shadow reads are simple little-endian byte assembly from `efuse_eeprom_data` at the requested offset. `EFUSE_ShadowRead` selects the 1-, 2-, or 4-byte helper based on `Type`.

## Dependencies

- Includes `drv_types.h`, `hal_data.h`, and `linux/jiffies.h`.
- Uses low-level I/O wrappers `rtw_read8`, `rtw_read16`, `rtw_write8`, and `rtw_write16` from `rtw_io.c`.
- Depends on HAL EFUSE operations: `Hal_GetEfuseDefinition`, `Hal_EfusePowerSwitch`, and `Hal_ReadEFuse`.
- Uses hardware register definitions such as `EFUSE_CTRL`, `EFUSE_WIFI`, `TYPE_EFUSE_REAL_CONTENT_LEN`, and `TYPE_EFUSE_MAP_LEN`.

## Integration Points

- Adapter EEPROM/EFUSE initialization calls `EFUSE_ShadowMapUpdate` to populate cached hardware configuration.
- Other driver configuration code can call `EFUSE_ShadowRead` to fetch MAC, RF, thermal, power, and board parameters from the shadow buffer without repeatedly powering EFUSE.
- The file relies on the I/O abstraction layer so EFUSE access works over the active host interface.
- HAL owns EFUSE geometry and map parsing; this file handles generic register sequencing and cache access.

## Risks

- `EFUSE_ShadowRead` and the static shadow read helpers do not bounds-check `Offset`; callers must ensure the requested width stays inside the HAL-reported map length.
- `efuse_OneByteRead` waits up to 1000 ms in one-millisecond chunks, which is expensive if hardware is absent or wedged.
- `EFUSE_Read1Byte` polls up to 1000 iterations without an explicit sleep, so timing behavior differs from `efuse_OneByteRead`.
- On autoload failure the shadow map becomes all `0xff`; downstream code must distinguish absent/invalid calibration from valid all-ones fields.
- Register bit manipulation around `0x34` and `EFUSE_CTRL` is hardware-specific; incorrect interface ordering or concurrent EFUSE access could corrupt reads.

## Test and Build Signals

- Build coverage should verify HAL EFUSE constants and I/O wrapper prototypes match this file.
- Hardware bring-up signals include successful shadow-map load, sane MAC/configuration values, and no repeated `0xff` reads when autoload succeeds.
- Failure-path checks should cover out-of-range byte reads, autoload failure fallback, and timeout behavior when EFUSE ready never asserts.
- Regression tests should compare `EFUSE_Read1Byte`/`efuse_OneByteRead` results for known addresses on supported hardware.
