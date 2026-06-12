# Research: sources/linux/drivers/net/wireless/realtek/rtw88/mac.h

## Purpose
`mac.h` declares MAC-layer constants and public low-level MAC APIs for rtw88. It captures hardware port counts, firmware memory bases, reserved-page counts, buffer sizes, and the functions implemented by `mac.c`.

## Important APIs/Data Structures
- Constants define port count, cut-version mask conversion, polling counts, packet/report/PHY-status buffer sizes, illegal firmware key marker, OCP memory bases, and reserved-page partition counts.
- Public functions include channel programming, power-sequence parsing, MAC power on/off, firmware page writes, firmware download, MAC init/postinit, queue flushing, FIFO setup, and DDMA-to-firmware FIFO transfer.
- `rtw_mac_flush_all_queues()` wraps `rtw_mac_flush_queues()` for all mac80211 hardware queues.

## Control Flow
The header itself only provides the all-queues inline helper. Runtime flow is implemented in `mac.c`, using these constants to drive firmware download, FIFO layout, reserved-page placement, and queue operations.

## Dependencies
The declarations depend on driver types such as `struct rtw_dev`, `struct rtw_fw_state`, and `struct rtw_pwr_seq_cmd`. Constants are consumed by `mac.c` and `fw.c`.

## Integration Points
`fw.c` uses reserved-page and firmware memory constants from this header. `mac80211.c` calls queue flush helpers in key, flush, and scan paths. HCI bus code can use `rtw_write_firmware_page()` through the operation table.

## Risks
Reserved-page count constants must remain consistent with firmware expectations and `mac.c` FIFO arithmetic. Memory base constants are hardware ABI values; a wrong base can corrupt firmware download or DDMA operations. `rtw_mac_flush_all_queues()` assumes `rtwdev->hw->queues` is valid and small enough for `BIT()`.

## Test/Build Signals
Compile signals are matching function definitions and included type visibility. Runtime validation includes FIFO setup accepting the reserved-page budget, firmware download using correct OCP bases, and all-queue flush covering every configured hardware queue.
