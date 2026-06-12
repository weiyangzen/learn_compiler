# Research: sources/linux/drivers/staging/rtl8723bs/include/rtl8723b_hal.h

## Purpose
Aggregates RTL8723B HAL definitions for firmware loading, EFUSE layout, C2H events, page boundaries, DMA sizing, package/multifunction metadata, and chip-specific initialization APIs.

## Important APIs/Data Structures
Includes chip headers (`rtl8723b_spec.h`, RF/DM/recv/xmit/cmd, power sequence, PHY config). Defines firmware constants (`FW_8723B_SIZE`, start/end addresses), `IS_FW_HEADER_EXIST_8723B`, `struct rt_firmware`, packed `struct rt_firmware_hdr`, TX/RX page and boundary constants, EFUSE constants, C2H event IDs, `struct c2h_evt_hdr_t`, package enum, and multifunction macros. APIs include firmware download/self-reset/variable init, antenna/default init, LLT table init, EEPROM/EFUSE parsing helpers, C2H packet/handler functions, hardware register get/set, beacon parameter init, 8051 reset, BT firmware download, CCX TX report handling, and RF gain offset parsing.

## Control Flow
HAL init uses this header to download firmware, initialize LLT/page boundaries, parse EFUSE data, set defaults, configure PHY/RF/MAC, and register chip operations. During runtime it handles C2H events, H2C-related state, beacon parameters, and hardware-variable get/set calls.

## Dependencies
Depends on `hal_data.h`, `hal_com.h`, `HalVerDef.h`, `Hal8192CPhyReg.h`, and the listed 8723B headers. Uses packed little-endian firmware header fields.

## Integration Points
Primary chip-specific hub for `hal_intf.h`, `sdio_hal.h`, `sdio_ops.h`, `rtw_efuse.h`, `rtw_eeprom.h`, `rtl8723b_xmit.h`, and `rtl8723b_recv.h`.

## Risks
Firmware header parsing and EFUSE offsets are ABI contracts. Page boundary constants directly affect TX/RX DMA layout. Packed structures and little-endian fields must remain exact. Multifunction BT/GPS flags influence coexistence behavior.

## Test/Build Signals
Build signal is successful inclusion of all chip HAL dependencies and implementations. Runtime signals include firmware download success, EFUSE parse logs, valid chip version, working C2H events, and stable TX/RX DMA operation.
