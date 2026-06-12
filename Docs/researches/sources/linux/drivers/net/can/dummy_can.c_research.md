# Research: sources/linux/drivers/net/can/dummy_can.c

## Purpose
Virtual dummy CAN driver primarily for exercising the CAN netlink interface, including classical CAN, CAN FD, CAN XL, TDC auto modes, and CAN XL PWM/TMS configuration without real hardware.

## Important APIs/data structures
`struct dummy_can` embeds `struct can_priv` and stores the netdevice pointer. Static timing constant tables define nominal, FD data, and XL data capabilities. Static TDC/PWM constants advertise automatic TDC and PWM ranges. Netdevice ops implement open, close, and immediate echo transmit.

## Control flow
Module init allocates one CAN netdevice with one echo slot, assigns netdev and ethtool ops, enables `IFF_ECHO`, fills clock, bitrate limit, timing constants, TDC/PWM constants, and ctrlmode support, then registers the CAN device. Open prints current timing and mode information under debug, calls `open_candev()`, and starts the queue. TX validates the skb, queues it to echo slot 0, immediately retrieves the echo skb, and updates TX stats. Exit unregisters and frees the device.

## Dependencies
It depends on SocketCAN device and skb helpers, CAN bit timing/netlink structures, netdevice APIs, module init/exit, and unit constants.

## Integration points
The driver is a test surface for `can/dev/netlink.c`, `bittiming.c`, `calc_bittiming.c`, and skb echo behavior. It registers like a normal CAN netdevice through `register_candev()`.

## Risks
There is a single global instance and one echo slot, so it is intentionally minimal rather than scalable. It does not simulate bus errors, arbitration, or real hardware timing; successful configuration only verifies framework paths.

## Test/build signals
Runtime test signals include successful module load, a `can%d` dummy interface, `ip link` configuration of FD/XL/TDC/PWM options, debug timing dumps on open, immediate local echo on transmit, and clean unregister on unload.
