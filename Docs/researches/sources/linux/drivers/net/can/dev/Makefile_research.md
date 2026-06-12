# Research: sources/linux/drivers/net/can/dev/Makefile

## Purpose
This Makefile composes the generic SocketCAN device support library. It builds a core `can-dev.o` object and conditionally adds timing, netlink, length, and RX offload helpers based on Kconfig symbols.

## Important APIs/data structures
- `can-dev-y += skb.o` is always included when `CONFIG_CAN_DEV` is enabled.
- `calc_bittiming.o` is included with `CONFIG_CAN_CALC_BITTIMING`.
- `bittiming.o`, `dev.o`, `length.o`, and `netlink.o` are included with `CONFIG_CAN_NETLINK`.
- `rx-offload.o` is included with `CONFIG_CAN_RX_OFFLOAD`.

## Control flow
There is no runtime flow. Build composition determines which exported helper symbols are available to CAN controller drivers.

## Dependencies
- Depends on CAN subsystem Kconfig symbols.
- Controller drivers such as CC770, CTU CAN FD, dummy CAN, and ESDACC consume these helpers.

## Integration points
- The resulting `can-dev.o` module/library is the common integration point for CAN netdevices.
- Conditional object inclusion mirrors feature availability: netlink configuration, bit timing calculation, and RX offload are optional.

## Risks
- Drivers using optional helpers must depend on the corresponding Kconfig options.
- Moving APIs between objects can create link issues if Kconfig dependencies are incomplete.

## Test/build signals
- Successful builds under combinations of `CONFIG_CAN_DEV`, `CONFIG_CAN_NETLINK`, `CONFIG_CAN_CALC_BITTIMING`, and `CONFIG_CAN_RX_OFFLOAD` validate composition.
