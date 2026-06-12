# Research: sources/linux/drivers/gpu/host1x/hw/debug_hw_1x06.c

## Purpose
Implements newer host1x debug register readers for HW6+ channel-local and hypervisor-backed FIFO/CDMA state.

## Important APIs/data structures
Provides generation-specific CDMA, FIFO, and mlock display helpers used by the common `host1x_debug_ops` table.

## Control flow
The helpers read channel-local DMA registers, command FIFO peek registers from hypervisor space, channel status/class/offset registers, and newer mlock ownership registers, then emit formatted debug lines.

## Dependencies
Depends on HW6+ VM/hypervisor/channel register macros, `host1x_hypervisor_readl()`, and the generic output abstraction.

## Integration points
Used by host1x06/07/08 instantiations to support debugfs status on Tegra186+ style devices.

## Risks
The debug path assumes hypervisor register access exists for FIFO peeking. Missing or incorrectly mapped `hv_regs` can make debug output incomplete or invalid.

## Test/build signals
Runtime signal is `status_all` output showing channel-local GET/PUT and FIFO state on HW6+ devices. Build signal is macro compatibility with newer hardware headers.
