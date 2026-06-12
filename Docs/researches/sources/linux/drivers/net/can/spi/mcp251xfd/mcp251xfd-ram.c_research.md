# Research: sources/linux/drivers/net/can/spi/mcp251xfd/mcp251xfd-ram.c

## Purpose
`mcp251xfd-ram.c` computes valid RX/TX object counts and IRQ coalescing reservations for a CAN controller with fixed message RAM. Although located in the MCP251xFD driver, the logic is generic over `struct can_ram_config`.

## Important APIs/data structures
The exported helper is `can_ram_get_layout()`. Internal helpers `can_ram_clamp()` and `can_ram_rounddown_pow_of_two()` enforce minimums, maximums, FIFO depth, and power-of-two object counts. The key inputs are `struct can_ram_config`, optional `struct ethtool_ringparam`, optional `struct ethtool_coalesce`, and a boolean CAN-FD mode selector. Output is `struct can_ram_layout`.

## Control flow
The layout calculation first computes defaults, then maximums, then current requested values. Defaults reserve default TX objects and allocate remaining RAM to RX. Maximums calculate RX and TX separately while preserving minimum space for the opposite direction. Current values honor ethtool ring settings, clamp oversized CAN-classic settings when in CAN-FD mode, reserve part of the first FIFO for RX/TX coalescing if requested, and then recompute the opposite direction from remaining RAM.

## Dependencies
The file depends on `mcp251xfd-ram.h`, kernel clamp/min/rounddown helpers, and ethtool structure definitions provided through the header.

## Integration points
`mcp251xfd-ethtool.c` uses this function for user-facing ring and coalescing reports/updates. `mcp251xfd-ring.c` uses the same result when allocating runtime rings, so ethtool and hardware setup share one sizing policy.

## Risks
The main risks are off-by-one FIFO sizing, RAM overcommit, and coalescing reservations that leave too few normal FIFO elements. Because the hardware FIFO index math assumes powers of two, incorrect rounding would affect RX/TEF/TX ring wrap logic.

## Test/build signals
Compilation checks the exported prototype. Functional signals include ethtool max/current values matching controller RAM limits, successful reopening after CAN/CAN-FD mode switches, and no `mcp251xfd_ring_init()` RAM overuse errors.
