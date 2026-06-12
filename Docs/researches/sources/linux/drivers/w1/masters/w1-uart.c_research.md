# Research: sources/linux/drivers/w1/masters/w1-uart.c

## Purpose
`w1-uart.c` implements a 1-Wire bus master on top of the serial device bus. It synthesizes 1-Wire reset and touch-bit waveforms by changing UART baud rates and transmitting carefully chosen bytes, then interprets the echoed received byte as bus state.

## Important APIs/data structures
- `struct w1_uart_config`: actual baud rate, post-cycle delay, and transmit byte for one 1-Wire operation.
- `struct w1_uart_device`: serdev handle, embedded `w1_bus_master`, reset/touch configs, completion, and receive state.
- `struct w1_uart_limits`: timing limits used to derive UART packets.
- `w1_uart_set_config*()`: computes reset, write-zero, and write-one/read timing.
- `w1_uart_serdev_tx_rx()`: sends one byte and waits for one received byte.
- `w1_uart_reset_bus()` / `w1_uart_touch_bit()`: callbacks registered with the w1 core.

## Control flow
- Probe allocates `w1_uart_device`, initializes completions and locks, attaches serdev callbacks, opens/configures the serial device, and registers the embedded w1 master.
- Configuration requests default or device-tree override baud rates (`reset-bps`, `write-0-bps`, `write-1-bps`) and rejects actual baud rates that cannot satisfy 1-Wire timing windows.
- A reset transmits the reset pattern at reset baud and reports presence when the received byte differs from the transmitted byte.
- A touch bit uses the write-zero config for `0` or write-one/read config for `1`; a matching receive byte means the bus stayed high.
- Remove unregisters the w1 master, relying on devres for serdev close and memory cleanup.

## Dependencies
- Serdev framework for UART access and receive callbacks.
- Device tree for compatible `w1-uart` and optional baud-rate properties.
- Generic w1 bus master callbacks, especially `reset_bus` and `touch_bit`.
- Kernel completion and mutex primitives for synchronous byte exchange.

## Integration points
- Registers a `struct w1_bus_master` whose timing is implemented by `w1_uart_reset_bus()` and `w1_uart_touch_bit()`.
- Receives bytes asynchronously via `serdev_device_ops.receive_buf` and synchronizes them with w1 core operations.
- Feeds `w1_io.c` with a complete `touch_bit` and `reset_bus` implementation, so generic byte/block operations can be built above it.

## Risks
- Actual UART baud rates may differ from requested values; the driver rejects values outside the derived 1-Wire windows, but marginal hardware can still fail.
- The receive path expects exactly one byte per operation; extra or missing bytes turn into `-EIO`.
- `mutex_trylock()` in the transmit/receive path treats concurrent unexpected receive activity as an error.
- Long write/read transactions repeatedly change baud rates and depend on UART latency and echo wiring.

## Test/build signals
- Builds as a serdev driver with `module_serdev_device_driver()`.
- Device-tree compatible string is `w1-uart`.
- Probe failures include explicit messages for parity or per-operation timing config.
- Runtime signal: reset presence and touch-bit behavior should allow normal w1 slave discovery through the core search thread.
