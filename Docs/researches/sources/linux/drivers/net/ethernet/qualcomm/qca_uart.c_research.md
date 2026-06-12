# Research: sources/linux/drivers/net/ethernet/qualcomm/qca_uart.c

## Purpose
This file implements the QCA7000 Ethernet-over-UART driver using Linux serdev. It presents a netdev, frames Ethernet packets with the shared QCA7K format, decodes incoming UART bytes, and writes framed packets through the serial device.

## Important APIs/Data Structures
- `struct qcauart` stores netdev, transmit lock/work, serdev device, frame decoder, RX skb, and TX buffer/progress pointers.
- `qca_tty_receive()` is the serdev receive callback and RX decoder.
- `qcauart_transmit()` is scheduled when UART write space becomes available.
- `qca_tty_wakeup()` schedules transmit work from serdev.
- Netdev callbacks handle open, close, xmit, TX timeout, init, and uninit.
- `qca_uart_probe()` and `qca_uart_remove()` manage serdev/netdev lifecycle.

## Control Flow
Probe allocates and sets up an Ethernet netdev, initializes the UART framing FSM, lock, work item, baud rate, MAC address, carrier, serdev callbacks, opens the serial device, sets baud and flow control, and registers the netdev. RX bytes are fed one by one to `qcafrm_fsm_decode()`; complete frames are handed to the network stack. TX builds a framed packet in a preallocated buffer, stops the netdev queue, writes as much as serdev accepts, and stores remaining bytes for workqueue continuation.

## Dependencies
The file depends on Linux serdev, netdevice, Ethernet, OF, skb, workqueue, spinlock, and module APIs. It uses shared framing functions and limits from `qca_7k_common.h`.

## Integration Points
It matches DT compatible `qca,qca7000` as a serdev device. It shares the same wire framing as the SPI driver but starts the decoder at the QCA header because UART has no SPI hardware length prefix.

## Risks
TX uses a single buffer protected by a spinlock and assumes only one packet is outstanding while the queue is stopped. TX byte statistics count bytes written to serdev immediately, while packet count is incremented when all bytes are flushed. RX must allocate a replacement skb after each complete frame; allocation failure increments errors and stops decoding until resources return. Flow control is explicitly disabled, so baud rate and peer buffering matter.

## Test/Build Signals
Build with serdev and QCA UART support. Runtime signals include successful baud-rate setup, registered netdev, RX/TX packet counters under UART traffic, no repeated invalid length/tail RX errors, and TX queue waking after partial writes.
