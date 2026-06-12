# Research: sources/linux/drivers/staging/rtl8723bs/include/hal_com_h2c.h

## Purpose
This header defines common host-to-controller command payload lengths and the reserved-page location structure used by firmware power-save and media-status workflows.

## Important APIs and Data Structures
Length constants include `H2C_RSVDPAGE_LOC_LEN`, `H2C_MEDIA_STATUS_RPT_LEN`, `H2C_PWRMODE_LEN`, `H2C_PSTUNEPARAM_LEN`, `H2C_MACID_CFG_LEN`, and `H2C_RSSI_SETTING_LEN`. `struct rsvdpage_loc` stores firmware reserved-page offsets for probe response, PS-Poll, null data, QoS null, and BT QoS null frames.

## Control Flow
There is no executable control flow. The constants size H2C command payloads, while `struct rsvdpage_loc` is populated by reserved-page download code outside this file and passed to firmware commands.

## Dependencies
The header is self-contained except for the `u8` type supplied by surrounding driver includes. It is included directly by `rtl8723b_hal_init.c` and `sdio_halinit.c`.

## Integration Points
`rtl8723b_hal_init.c` initializes firmware variables and triggers reserved-page downloads through `SetHwReg8723B()`. `sdio_halinit.c` includes this header for firmware/H2C-related setup and calibration notification. The structure aligns with fake Tx descriptor generation for PS-Poll/null/BT QoS null reserved frames in `rtl8723b_fill_fake_txdesc()`.

## Risks
Payload lengths are firmware ABI constants. If they do not match the firmware command parser, H2C commands can be truncated or overrun. Reserved-page location ordering must match firmware expectations. Because the header does not include type definitions, it relies on include order for `u8`.

## Test and Build Signals
Build signals include successful inclusion in HAL C files. Runtime signals include firmware power-save H2C commands accepted, media status reports working, reserved-page downloads locating the expected frames, and no firmware stalls due to malformed H2C payload lengths.
