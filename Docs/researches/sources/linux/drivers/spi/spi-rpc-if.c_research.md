# Research: sources/linux/drivers/spi/spi-rpc-if.c

## Purpose

This file adapts the Renesas RPC-IF hardware block to the SPI memory framework. It is a thin SPI-facing wrapper around the shared RPC-IF memory engine, converting `spi_mem_op` operations into `struct rpcif_op` and exposing manual and direct-map transfer callbacks.

## Important APIs and Data Structures

- `rpcif_spi_mem_prepare()` maps command, address, dummy, data direction, data buffers, and bus widths from `spi_mem_op` into `struct rpcif_op`.
- `rpcif_spi_mem_ops` implements `.supports_op`, `.exec_op`, `.dirmap_create`, `.dirmap_read`, and `.dirmap_write`.
- The SPI controller private data is a `struct rpcif` supplied and initialized through RPC-IF helper APIs.

## Control Flow

Probe allocates a SPI host, initializes RPC-IF software state against the parent device, binds the controller node to the parent OF node, enables runtime PM on the RPC-IF device, initializes hardware, and registers a one-chip-select SPI memory controller.

For normal operations, `.exec_op` prepares the RPC-IF operation and invokes `rpcif_manual_xfer()`. For direct mapping, `.dirmap_create` validates size, operation support, hardware dirmap availability, and write support on XSPI; reads and writes then prepare an offset/length-adjusted operation and call `rpcif_dirmap_read()` or `xspi_dirmap_write()`.

## Dependencies

The driver depends on the SPI and SPI memory frameworks, platform driver binding, runtime PM, unaligned helpers, and the external RPC-IF API declared by `<memory/renesas-rpc-if.h>`.

## Integration Points

The platform ID table binds `"rpc-if-spi"`. The controller exposes one chip select, 8-bit words, CPOL/CPHA, quad TX/RX mode bits, half-duplex behavior, and SPI memory operations only. Suspend/resume call `spi_controller_suspend()`/`resume()`, and resume also reinitializes RPC-IF hardware.

## Risks

This wrapper assumes the parent RPC-IF device is already present and owns the real hardware state. It rejects offsets and lengths above 32-bit address space, bus widths above quad, and addresses longer than four bytes. Direct-map writes are only available when the RPC-IF instance reports XSPI support. Resume ignores the return value from `rpcif_hw_init()`, so hardware reinitialization failure may be hidden.

## Test and Build Signals

The module registers through `module_platform_driver(rpcif_spi_driver)`. Source-visible validation points include default SPI memory operation checks, direct-map capability checks, controller registration failure logging, and PM suspend/resume callbacks.
