# Research: sources/linux/drivers/net/wireless/mediatek/mt7601u/mcu.c

## Purpose
This file implements MT7601U MCU command transport and firmware loading. It wraps command payloads in MT76 DMA descriptors, sends them over the USB in-band command endpoint, waits for firmware command responses, and exposes helper operations for calibration and batched register writes.

## Important APIs/data structures
- `mt7601u_mcu_init()` initializes the MCU path, loads firmware, and sets `MT7601U_STATE_MCU_RUNNING`.
- `mt7601u_mcu_cmd_init()` selects the MCU command queue and arms the command-response URB.
- `mt7601u_mcu_cmd_deinit()` kills and frees the response URB.
- `mt7601u_mcu_calibrate()` and `mt7601u_mcu_tssi_read_kick()` are PHY-facing command helpers.
- `mt7601u_write_reg_pairs()` and `mt7601u_burst_write_regs()` split register programming into MCU-sized in-band packets.
- `struct mt76_fw_header` and `struct mt76_fw` describe the firmware image: ILM length, DLM length, versions, IVB, and code payload.

## Control flow
Firmware load starts in `mt7601u_mcu_init()`, which calls `mt7601u_load_firmware()`. That enables USB DMA, checks whether firmware is already running, requests one of two firmware paths, validates image lengths, resets/configures FCE/PBF state, and calls `mt7601u_upload_firmware()`. Upload copies ILM and DLM chunks through `mt7601u_dma_fw()`, which repeatedly submits DMA URBs via `__mt7601u_dma_fw()` and waits for `MT_MCU_COM_REG1` handshakes.

Command send flow starts with a caller allocating an skb payload, then `mt7601u_mcu_msg_send()` serializes access with `dev->mcu.mutex`, assigns a nonzero sequence when a response is needed, wraps the skb as a DMA command, submits a synchronous bulk message, and optionally calls `mt7601u_mcu_wait_resp()`. Response waiting consumes the pre-submitted response URB, checks event type and sequence, then immediately re-submits the same response buffer.

## Dependencies
The file depends on USB helpers from `usb.c`/`usb.h`, DMA descriptor helpers from `dma.h`, register constants from `regs.h`, MCU enums from `mcu.h`, device state from `mt7601u.h`, and tracepoints from `trace.h`. Firmware loading depends on Linux firmware APIs and USB coherent DMA buffers.

## Integration points
PHY code calls calibration and TSSI helpers. Register initialization tables can be sent through `mt7601u_write_reg_pairs()` and `mt7601u_burst_write_regs()`. USB probe/resume paths rely on `mt7601u_mcu_init()` as part of hardware initialization, while teardown paths must call `mt7601u_mcu_cmd_deinit()` after command responses are no longer needed.

## Risks
The command response flow relies on strict sequence matching and a continuously rearmed URB; missed completions or stale completions can cause timeouts or misleading error logs. Firmware upload is highly timing-sensitive and recursively chunks transfers, so transfer-size or handshake changes can break boot. `mt7601u_write_reg_pairs()` and burst writes use recursive calls, which are bounded by table size but still assume moderate initialization arrays.

## Test/build signals
Compile coverage should include `CONFIG_MT7601U` and firmware declarations via `MODULE_FIRMWARE` in the USB module. Runtime signals include firmware version logging, "Firmware running!" debug output, absence of MCU response timeout messages, and successful PHY calibration commands during channel setup.
