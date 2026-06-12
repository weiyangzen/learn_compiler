# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt76x02_usb_mcu.c

## Purpose
Shared USB MCU transport for mt76x02. It sends in-band MCU commands over USB bulk endpoints, waits for command-done responses, handles random register read/write payloads, resets firmware, uploads firmware chunks, and installs mt76 MCU ops.

## Important APIs/Data Structures
Important APIs are `mt76x02u_init_mcu`, `mt76x02u_mcu_fw_reset`, and `mt76x02u_mcu_fw_send_data`. Internal helpers include `mt76x02u_mcu_send_msg`, `mt76x02u_mcu_wait_resp`, random read/write pair handlers, and firmware chunk sender.

## Control Flow
Command send allocates an skb, prepends mt76x02 USB DMA info with command type/sequence, sends via `MT_EP_OUT_INBAND_CMD`, then optionally polls `MT_EP_IN_CMD_RESP` for matching command-done events. Random writes recurse over max in-band payload chunks; reads store response values into the caller-supplied reg-pair array. Firmware upload writes FCE address/length, sends padded chunks, and advances the CPU descriptor index.

## Dependencies
Depends on mt76 USB bulk/vendor helpers, shared DMA/MCU bitfields, shared response parser, skb allocation, MCU mutex serialization, and firmware loader callers.

## Integration Points
Installed by USB probe code as `mcu_ops`; used by mt76x0 USB firmware loader and USB command users. It bridges common mt76 MCU APIs to USB endpoint semantics.

## Risks
Response matching has limited retries and reports transport errors. Multi-read supports only one command worth of pairs. Recursive random writes can partially succeed before an error. Firmware chunk alignment and FCE descriptor advancement are hardware-sensitive.

## Test/Build Signals
Build requires mt76 USB symbols and common MCU parser. Runtime signals include successful firmware upload, MCU command responses without sequence errors, and working random register access over USB.
