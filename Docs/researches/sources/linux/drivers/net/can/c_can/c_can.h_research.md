# Research: sources/linux/drivers/net/can/c_can/c_can.h

## Purpose
This header defines the shared register maps, private data structures, driver-data contracts, and exported function declarations for the Bosch C_CAN/D_CAN common core and its platform/PCI wrappers.

## Important APIs/data structures
`enum reg` assigns symbolic register indexes used by the common core. `reg_map_c_can[]` and `reg_map_d_can[]` translate those indexes to byte offsets for C_CAN and D_CAN layouts. `enum c_can_dev_id` identifies the IP variant.

`struct c_can_driver_data` describes variant id, message-object count, and optional RAMINIT metadata. `struct c_can_raminit` describes syscon-based RAM initialization. `struct c_can_tx_ring` tracks TX head/tail/object count. `struct c_can_priv` is the common per-device state, embedding `struct can_priv`, NAPI, netdev/device pointers, message-object ranges, register access callbacks, type, RAMINIT callback, and receive command state.

The header declares `alloc_c_can_dev()`, `free_c_can_dev()`, `register_c_can_dev()`, `unregister_c_can_dev()`, optional PM helpers, and `c_can_ethtool_ops`.

## Control flow
Bus wrappers allocate a netdev with `alloc_c_can_dev()`, fill `struct c_can_priv` fields such as `base`, `regs`, register callbacks, clock frequency, type, IRQ, device pointer, and optional RAMINIT callback, then call `register_c_can_dev()`. The common core uses the inline TX helpers to manage ring state differently for D_CAN and C_CAN priority behavior.

## Dependencies
The header depends on SocketCAN definitions through users of `struct can_priv`, netdevice/NAPI definitions, regmap for RAMINIT, and the bus wrappers' MMIO accessors. It intentionally abstracts 16-bit, 32-bit-aligned, and native 32-bit register access through callbacks.

## Integration points
`c_can_main.c`, `c_can_ethtool.c`, `c_can_platform.c`, and `c_can_pci.c` include this header. It is the local ABI between the common core and bus-specific transport/resource code.

## Risks
Register map indexes must remain synchronized with `enum reg`; common code assumes adjacent indexes for 32-bit composed accesses. `struct c_can_priv` layout has `struct can_priv` first for CAN helpers. TX free-space logic differs by IP type, so wrong `type` setup in wrappers changes queue behavior.

## Test/build signals
Build signals are all C_CAN objects compiling against the same declarations and no sparse/type warnings in callback assignments. Runtime signals come from platform and PCI devices exercising both C_CAN and D_CAN register maps, 32-bit accessors, RAMINIT paths, and TX ring wrap behavior.
