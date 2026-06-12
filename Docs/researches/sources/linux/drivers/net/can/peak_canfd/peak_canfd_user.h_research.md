# Research: sources/linux/drivers/net/can/peak_canfd/peak_canfd_user.h

## Purpose
`peak_canfd_user.h` is the internal interface between shared PEAK CAN FD uCAN logic and concrete hardware transports. It defines the private netdevice state and public helper functions used by the PCIe driver.

## Important APIs/data structures
`struct peak_canfd_priv` embeds `struct can_priv`, stores the netdevice pointer, channel index, bus error counters, echo skb index/lock, command buffer state, and transport callbacks. Callback groups cover command pre/write/post hooks, TX path enabling, TX message allocation, and TX message submission. Public helpers are `alloc_peak_canfd_dev()`, `peak_canfd_handle_msg()`, and `peak_canfd_handle_msgs_list()`. `PCANFD_ECHO_SKB_DEF` lets transports request the default shared echo depth.

## Control flow
A transport allocates a netdevice with `alloc_peak_canfd_dev(sizeof_transport_priv, index, echo_skb_max)`, then fills command and TX callbacks plus command buffer storage. The shared driver calls those callbacks during open, mode changes, bittiming setup, and TX. The transport calls `peak_canfd_handle_msgs_list()` from its RX/IRQ path to feed uCAN messages back into the shared logic.

## Dependencies
The header depends on `<linux/can/dev/peak_canfd.h>` for uCAN protocol structures such as `pucan_rx_msg` and `pucan_tx_msg`, plus netdevice and CAN types included transitively by users.

## Integration points
Included by both `peak_canfd.c` and `peak_pciefd_main.c`. It is the local ABI for adding another PEAK transport that reuses the uCAN command/message layer.

## Risks
The first fields and callback semantics are assumed by transport code, including casts from `struct peak_canfd_priv *` to enclosing transport structs when the shared object is first member. Missing callbacks can cause null dereferences during open or TX. Command buffer length limits must match the transport command format.

## Test/build signals
Header changes should compile both PEAK source files. Runtime validation is indirect: successful command dispatch, TX allocation/submission, RX list parsing, and echo skb completion on the PCIe transport.
