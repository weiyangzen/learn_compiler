# Research: sources/linux/drivers/net/can/usb/ucan.c

## Purpose
Implements a SocketCAN USB driver for Theobroma Systems UCAN devices using protocol version 3. It configures devices through vendor control transfers and moves CAN traffic through bulk IN/OUT endpoint messages, including TX completion tracking, error-frame handling, bit timing setup, and bus-off restart.

## Important APIs/data structures
Protocol definitions include UCAN control commands, mode bits, filter subcommands, IN/OUT message types, and packed control/data messages. `struct ucan_priv` embeds `struct can_priv`, tracks USB/netdev pointers, endpoint addresses and sizes, RX/TX URB anchors, a control payload buffer, device-reported bit timing data, echo locking, and a TX context array. `struct ucan_urb_context` represents one in-flight TX echo slot. `struct ucan_device_info` stores the device-reported TX FIFO depth and `can_bittiming_const`.

Main functions include `ucan_probe()`, `ucan_disconnect()`, `ucan_open()`, `ucan_close()`, `ucan_start_xmit()`, `ucan_read_bulk_callback()`, `ucan_write_bulk_callback()`, `ucan_set_bittiming()`, `ucan_set_mode()`, `ucan_rx_can_msg()`, and `ucan_tx_complete_msg()`.

## Control flow
Probe validates endpoint count and sizes, reads the protocol version, rejects anything outside version 3, fetches device info, allocates a CAN netdev sized to the reported TX FIFO, parses bit timing and supported mode capabilities, resets the device, registers the CAN device, and logs firmware information. Open allocates the TX context array, prepares RX URBs, builds a start mode from selected CAN control modes plus bus-error reporting, starts the device over control pipe, calls `open_candev()`, submits all RX URBs, sets CAN state active, and starts the queue.

TX validates the skb, allocates a context, builds a coherent OUT URB containing a CAN frame or RTR DLC, puts the skb into the CAN echo stack, submits the URB, and relies on later IN endpoint TX-complete records to release echo state and update TX stats. RX completion walks 4-byte-aligned concatenated IN messages. RX frame messages decode CAN IDs, DLC, RTR, error-frame state transitions, and stats before `netif_rx()`. TX-complete messages may contain multiple echo completions and release contexts, wake the queue, and either get or free echo skbs. Close kills TX and RX URBs, sends STOP and RESET commands, releases contexts, and closes the CAN device.

## Dependencies
It depends on Linux USB control and bulk APIs, coherent DMA buffers, netdevice and ethtool operations, SocketCAN helpers from `linux/can/dev.h`, `linux/can/error.h`, skb APIs, spinlocks, anchors, and little-endian protocol conversion.

## Integration points
The module registers a USB driver with a Theobroma vendor/product ID table. It integrates with SocketCAN through `alloc_candev()`, `register_candev()`, `open_candev()`, `close_candev()`, CAN bit timing callbacks, mode restart callback, echo skb helpers, and standard netdev TX/RX stats. Ettool timestamp info uses the generic software timestamp helper.

## Risks
Probe trusts device-reported timing and FIFO data after sanity checks; invalid firmware requires an update rather than fallback. `ucan_start_xmit()` computes `echo_index = context - up->context_array` before checking for a null context, which makes the null path dependent on compiler/runtime behavior even though allocation should normally succeed while the queue is running. TX completion from the device is authoritative for successful USB submissions, so missing completion records can hold contexts and stop the queue. Error-frame filtering depends on CAN_CTRLMODE_BERR_REPORTING and state-change detection. RX parsing must respect message length and 4-byte alignment to avoid dropping or misreading concatenated messages.

## Test/build signals
Build signals include the standalone `ucan` USB module and protocol structs compiling with packed layout. Runtime signals include probe logs for interface number, protocol-version rejection, firmware-update failure messages, registered device and firmware string logs, successful bit timing control transfers, RX/TX stats, queue stop/wake behavior matching TX FIFO depth, CAN error frames and bus-off restart, and warnings for invalid message lengths, invalid TX echo indexes, or URB resubmission failures.
