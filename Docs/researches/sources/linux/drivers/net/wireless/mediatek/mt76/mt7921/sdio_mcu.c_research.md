# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7921/sdio_mcu.c

## Purpose
This file adapts MT7921 MCU messaging and power ownership control for the SDIO transport. It defines how MCU packets are formatted for SDIO, how firmware is started, and how driver-own/firmware-own transitions are negotiated.

## Important APIs and Data Structures
- `mt7921s_mcu_send_message()` fills a connac2 MCU TX descriptor, adds the USB/SDIO transport header, pads to a 4-byte boundary, queues to `MT_MCUQ_WM`, and kicks the queue.
- `mt7921s_mcu_init()` installs SDIO-specific `mt76_mcu_ops`, forces driver ownership, runs firmware, and marks `MT76_STATE_MCU_RUNNING`.
- `mt7921s_mcu_drv_pmctrl()` clears firmware-own request, waits for `WHLPCR_IS_DRIVER_OWN`, and after firmware is running waits for the D2H mailbox driver-own bit.
- `mt7921s_mcu_fw_pmctrl()` clears mailbox ACK, sets firmware-own request, waits for driver-own to clear, and updates PM awake/doze accounting.
- `struct mt76_mcu_ops`, `struct mt76_connac_pm`, `struct mt76_sdio`, and SDIO registers `MCR_WHLPCR`, `MCR_D2HRM3R`, and `MCR_WSICR` are central.

## Control Flow
MCU init first calls `mt7921s_mcu_drv_pmctrl()` so SDIO register and firmware download access are legal. It then assigns the SDIO MCU ops and calls shared `mt7921_run_firmware`.

For each outgoing MCU message, the send path refuses work during firmware assertion, fills the common MCU descriptor, sets a 3-second timeout, switches packet type to firmware-download for `FW_SCATTER`, adds SDIO framing, pads, enqueues, and kicks the MCU queue.

Power control moves between driver and firmware ownership with register writes plus polling. PM statistics are updated only after ownership succeeds.

## Dependencies
The implementation depends on Linux SDIO APIs, `readx_poll_timeout`, mt76 queue helpers, connac2 MCU descriptor construction, shared mt792x USB/SDIO header helpers, and MT7921 response parsing from the core MCU file.

## Integration Points
`sdio_mac.c` calls these ownership helpers during reset. The MT7921 SDIO probe path uses `mt7921s_mcu_init` through HIF ops. The common mt76 MCU framework calls the installed `mcu_skb_send_msg`, parse, read, and write callbacks.

## Risks
- Firmware assertion makes sends return `-EBUSY`; callers must handle this as a recovery condition rather than a normal command failure.
- Ownership polling timeouts return `-EIO` and can leave PM state inconsistent if higher layers do not reset.
- Packet type, headroom, tailroom, and padding must match SDIO firmware expectations or command responses will be lost.
- PM accounting uses `jiffies` deltas and assumes wake/doze events are paired.

## Test and Build Signals
Build signals include successful MT7921 SDIO compilation with `mt76_mcu_ops` signatures. Runtime validation includes firmware download success, reliable driver-own/firmware-own transitions under suspend and idle, no MCU command timeouts during normal operation, and expected error logs for forced ownership failures.
