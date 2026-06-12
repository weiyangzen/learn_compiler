# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mcu.c

## Purpose
This common file implements the generic mt76 MCU message transport wrapper. It allocates command SKBs, serializes command submission, waits for firmware responses, handles retries, and sends firmware images in chunks.

## Important APIs/Data Structures
- `__mt76_mcu_msg_alloc()` allocates an SKB with per-chip headroom and tailroom.
- `mt76_mcu_send_and_get_msg()` is the high-level message API, with an optional direct chip hook.
- `mt76_mcu_skb_send_and_get_msg()` prepares, sends, waits, parses, retries, and returns response SKBs.
- `mt76_mcu_get_response()` blocks on `dev->mcu.wait` and dequeues `dev->mcu.res_q`.
- `mt76_mcu_rx_event()` appends firmware event SKBs to the response queue.
- `__mt76_mcu_send_firmware()` streams firmware chunks through `mt76_mcu_send_msg()`.

## Control Flow
A caller builds or passes an SKB, then the common send path takes `dev->mcu.mutex`. If the chip provides `mcu_skb_prepare_msg`, it can add headers and sequence state. The chip `mcu_skb_send_msg` transmits the SKB; if a response is requested, the common loop waits until timeout, asks the chip parser to validate sequence/command, and retries using the original SKB when supported.

## Dependencies
The implementation depends on `struct mt76_mcu_ops`, SKB queues, wait queues, jiffies timeouts, mutex serialization, queue cleanup hooks, and reset/bus-hung state bits.

## Integration Points
Chip files such as `mt7603/mcu.c` install `dev->mcu_ops` and feed MCU events from RX descriptor handling through `mt76_mcu_rx_event()`. Firmware download uses the same queue machinery as runtime commands.

## Risks
MCU messaging is serialized and timeout-sensitive. Incorrect sequence parsing can discard valid responses or match stale ones. Retry uses an extra SKB reference and relies on chip send semantics consuming SKBs correctly. During SDIO reset/bus-hung state the function can fail early.

## Test/Build Signals
Build signals are the presence of chip `mt76_mcu_ops` implementations matching this interface. Runtime signals include successful firmware download, command responses without timeout logs, retry recovery when firmware drops a message, and no leaked response SKBs on teardown.
