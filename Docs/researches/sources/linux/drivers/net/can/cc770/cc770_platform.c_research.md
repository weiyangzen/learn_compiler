# Research: sources/linux/drivers/net/can/cc770/cc770_platform.c

## Purpose
`cc770_platform.c` is the platform-bus wrapper for CC770/AN82527 CAN controllers. It supports device tree and legacy platform data, maps memory resources, configures chip clock/interface options, and registers the shared CC770 netdevice core.

## Important APIs/data structures
- `cc770_platform_read_reg()` and `cc770_platform_write_reg()` implement byte MMIO accessors.
- `cc770_get_of_node_data()` parses Bosch-specific device tree properties for clock, CPU interface, bus config, clock output, and signal options.
- `cc770_get_platform_data()` consumes `struct cc770_platform_data`.
- The OF match table supports `"bosch,cc770"` and `"intc,82527"`.

## Control flow
Probe fetches memory and IRQ resources, requests and maps the memory region, allocates a CC770 netdevice, installs MMIO accessors and IRQ flags, parses OF or platform data, stores driver data, and calls `register_cc770dev()`. Remove unregisters the CAN device, unmaps memory, frees the netdevice, and releases the region.

## Dependencies
- Depends on `cc770.h` and `cc770.c` exports.
- Uses OF helpers from `linux/of.h` and platform resource APIs.
- Uses `linux/can/platform/cc770.h` for data structure and register configuration bits.

## Integration points
- Device tree bindings drive board-specific clock and transceiver wiring behavior.
- The wrapper attaches the netdevice to the platform device with `SET_NETDEV_DEV()` for sysfs/device-model integration.
- Shared CC770 core handles all netdev, IRQ, and CAN frame behavior after registration.

## Risks
- Incorrect clock or divide settings lead to invalid bit timing because `priv->can.clock.freq` is derived here.
- Clock-out setup silently ignores invalid divisors except for debug logging.
- Probe uses manual resource management, so failure path ordering must release mappings and regions correctly.

## Test/build signals
- Build signal is successful compilation of the platform CC770 driver.
- Runtime signals include matching OF compatible or platform data, successful MMIO mapping, debug log of clock/interface values, and a registered CAN netdevice.
