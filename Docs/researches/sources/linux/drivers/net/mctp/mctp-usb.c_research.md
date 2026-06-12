# Research: sources/linux/drivers/net/mctp/mctp-usb.c

## Purpose
Implements DMTF DSP0283 MCTP-over-USB as a USB class driver exposing each matching interface as an MCTP netdev.

## Important APIs/Data Structures
`struct mctp_usb` holds the USB device/interface, endpoint addresses, netdev, one TX URB, one RX URB, stopped flag, and delayed retry work. The transport uses `struct mctp_usb_hdr`, USB bulk URBs, `net_device_ops`, and dynamic per-cpu netdev stats.

## Control Flow
USB probe validates one bulk IN and one bulk OUT endpoint, allocates `mctpusb%d`, allocates URBs, and registers with `MCTP_PHYS_BINDING_USB`. Open clears `stopped`, starts the queue, and submits an RX URB. TX prepends the DMTF USB header, submits the OUT URB, and stops the queue until completion. RX completion validates one or more USB-framed MCTP packets in the transfer, clones/trims skbs for concatenated packets, injects each via `netif_rx`, then queues another IN URB or delayed retry on allocation/submission pressure.

## Dependencies
Depends on USB core, `linux/usb/mctp-usb.h` constants, MCTP core, netdevice dynamic stats, skbuff manipulation, and delayed work.

## Integration Points
Matches `USB_INTERFACE_INFO(USB_CLASS_MCTP, 0x0, 0x1)`. Network integration is through an `ARPHRD_MCTP` netdev with no hardware address and USB-specific MTU bounds.

## Risks
One TX URB means queue state and completion ordering are critical. RX parsing must reject invalid IDs, short packets, and incomplete concatenated frames without leaking skbs. Stop/disconnect must prevent retry work from resubmitting killed URBs.

## Test/Build Signals
Build should produce the `mctp-usb` USB driver. Runtime signals include probe on MCTP USB interfaces, successful open/stop cycles, repeated RX URB resubmission, correct handling of multi-packet transfers, and no retry after disconnect.
