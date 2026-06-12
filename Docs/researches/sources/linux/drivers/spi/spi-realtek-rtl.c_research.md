# Research: sources/linux/drivers/spi/spi-realtek-rtl.c

## Purpose

This file implements a simple half-duplex Realtek RTL SPI flash controller for RTL838x/RTL839x devices. It supports controller-managed chip select, one-byte and four-byte transfer granularity, and synchronous SPI core transfer completion.

## Important APIs/data structures

- `struct rtspi` stores the controller MMIO base.
- Register helpers use `REG(x)` to address SPI flash configuration, control/status, and data registers.
- `rt_set_cs()` drives CS0 through `RTL_SPI_SFCSR_CSB0`.
- `set_size()`, `wait_ready()`, `send4()`, `send1()`, `rcv4()`, and `rcv1()` implement the hardware transfer primitives.
- `transfer_one()` is the SPI controller transfer hook.
- `init_hw()` configures byte ordering, disables unused CS1, and selects CS0.

## Control flow

Probe allocates a SPI host, maps the platform MMIO resource, initializes hardware byte-order and chip-select state, marks the controller half-duplex, installs chip-select and transfer hooks, and registers the controller with devm management.

`transfer_one()` selects either TX or RX based on which buffer is present. TX transfers are emitted as as many four-byte writes as possible followed by one-byte writes. RX transfers mirror that with four-byte reads followed by one-byte reads. Each primitive waits for the controller ready bit, programs the transfer length, and accesses the data register. The transfer is finalized synchronously before returning.

## Dependencies

The driver depends on platform resources, OF matching, MMIO accessors, and SPI core support. It does not use interrupts, DMA, clocks, or PM hooks in this file.

## Integration points

- Registered as platform driver `"realtek-rtl-spi"`.
- Matched by OF compatibles `"realtek,rtl8380-spi"`, `"realtek,rtl8382-spi"`, `"realtek,rtl8391-spi"`, `"realtek,rtl8392-spi"`, and `"realtek,rtl8393-spi"`.
- Exposes a half-duplex SPI controller through `transfer_one()` and `set_cs()`.

## Risks

- `wait_ready()` is an unbounded busy loop; hardware lockup can hang the CPU.
- The driver only handles pure TX or pure RX transfers, not simultaneous full-duplex buffers.
- Probe maps resource errors to `-ENOMEM` in one path instead of returning the original error.
- Controller setup permanently disables CS1 and assumes CS0-only operation.
- No mode bits or bits-per-word mask are explicitly advertised, so defaults from the SPI core determine accepted devices.

## Test/build signals

Build requires platform/OF and SPI support. Runtime signals include successful MMIO mapping, controller registration, correct ready-bit polling during simple flash transfers, and working chip-select toggling around half-duplex operations.
