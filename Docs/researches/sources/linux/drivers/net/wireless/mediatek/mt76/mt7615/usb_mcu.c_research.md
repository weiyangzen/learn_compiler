# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7615/usb_mcu.c

## Purpose
`usb_mcu.c` implements MT7663 USB-specific MCU transport and power-on logic. It formats MCU commands, sends them through USB bulk endpoints with USB framing/padding, powers on firmware through vendor requests, and initializes MCU ops for USB firmware loading.

## Important APIs/Data Structures
- `mt7663u_mcu_send_message()` is the USB `mcu_skb_send_msg` callback.
- `mt7663u_mcu_power_on()` sends `MT_VEND_POWER_ON` and waits for `MT_TOP_MISC2_FW_PWR_ON`.
- `mt7663u_mcu_init()` installs USB MCU ops, handles power-off restart, enables firmware-download queue selection, loads firmware, and marks MCU running.
- Static `mt76_mcu_ops mt7663u_mcu_ops` sets USB headroom/tailroom and the common MT7615 response parser.

## Control Flow
MCU send first calls `mt7615_mcu_fill_msg()`. Firmware scatter commands use endpoint `MT_EP_OUT_AC_BE`; other commands use `MT_EP_OUT_INBAND_CMD`. The function prepends a 32-bit length, pads the skb to USB alignment plus tailroom, sends it by bulk message with a one-second timeout, and frees the skb.

MCU init enables firmware download selection in `MT_UDMA_TX_QSEL`. If the device was marked power-off, it restarts MCU state, waits for power-off indication, and powers on again. It loads firmware through `__mt7663_load_firmware()`, clears firmware-download selection, and sets `MT76_STATE_MCU_RUNNING`.

## Dependencies
- Includes `mt7615.h`, `mac.h`, `mcu.h`, and `regs.h`.
- Uses mt76 USB vendor and bulk helpers plus shared MCU fill/parse/restart/load helpers.
- Uses firmware state bits from `regs.h` and `mcu.h`.

## Integration Points
- Called by `mt7663u_init_work()` in `usb.c`.
- `mt7663u_mcu_power_on()` is also used during USB probe if hardware is not already in power-on state.
- Common MT7615 firmware command construction and response parsing keep USB behavior aligned with other transports.

## Risks
- `mt7663u_mcu_power_on()` currently returns `0` even after setting `ret = -EIO` on timeout; this deserves attention because callers may not observe power-on failure.
- USB command padding/framing must match firmware expectations; wrong length or endpoint selection breaks firmware download.
- `mt7663u_mcu_send_message()` always frees the skb, so callers must not use it after send.
- Firmware download queue selection must be cleared after load or later traffic can be misrouted.

## Test/Build Signals
- Firmware download should complete and set `MT76_STATE_MCU_RUNNING`.
- USB bulk command failures should propagate from `mt76u_bulk_msg()`.
- Power-cycle tests should verify firmware power-on polling and restart path behavior.
