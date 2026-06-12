# Research: sources/linux/drivers/net/can/c_can/c_can_ethtool.c

## Purpose
This file provides ethtool operations for C_CAN/D_CAN netdevices, currently ring-parameter reporting and timestamp capability reporting.

## Important APIs/data structures
`c_can_get_ringparam()` fills `struct ethtool_ringparam` using `struct c_can_priv` message-object counts. The exported `c_can_ethtool_ops` sets `.get_ringparam` and `.get_ts_info`.

## Control flow
When ethtool asks for ring parameters, the driver reports the hardware message-object count as both RX and TX maximum pending values, and reports the configured split as current RX/TX pending values. Timestamp info is delegated to `ethtool_op_get_ts_info`.

## Dependencies
The file depends on netdevice/ethtool APIs, SocketCAN netdev allocation, and `c_can.h` for `struct c_can_priv` and the exported ops declaration.

## Integration points
`register_c_can_dev()` assigns `dev->ethtool_ops = &c_can_ethtool_ops`, so both platform and PCI C_CAN devices expose these callbacks through the common core.

## Risks
The reported maxima are coarse because C_CAN message objects can be split differently in theory, while the common allocator uses a fixed half-TX split. Future dynamic ring sizing would require this file to distinguish maximum hardware capacity from current configured partitioning.

## Test/build signals
Build signal is successful linkage into the composite `c_can` object. Runtime checks include `ethtool -g <can-if>` showing RX/TX pending counts that match `alloc_c_can_dev()` and `ethtool -T` returning generic timestamp info.
