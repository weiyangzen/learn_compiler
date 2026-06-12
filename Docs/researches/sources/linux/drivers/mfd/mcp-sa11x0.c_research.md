# Research: sources/linux/drivers/mfd/mcp-sa11x0.c

## Purpose
This file implements the SA11x0 host controller for the generic MCP bus. It maps SA11x0 MCP registers, provides MCP operations, registers an MCP host device, and handles basic power management.

## Important APIs and Data Structures
`struct mcp_sa11x0` stores two mapped register bases and cached `MCCR0`/`MCCR1` values. Register offset macros such as `MCCR0()`, `MCDR2()`, and `MCSR()` compute MMIO addresses. `mcp_sa11x0` is the `struct mcp_ops` table supplying divisor, register read/write, enable, and disable callbacks.

## Control Flow
Probe requires platform data and two memory resources. It requests both regions, allocates an MCP host with private SA11x0 state, initializes cached control registers from platform data, maps both regions, initializes hardware registers, computes the read/write timeout from the serial clock, and calls `mcp_host_add()`. Register writes and reads use `MCDR2`, poll completion bits in `MCSR`, and warn on timeout. Remove unregisters the MCP host, unmaps memory, frees the host, and releases regions. Suspend disables the MCP enable bit; resume restores cached registers.

## Dependencies
The file depends on SA11x0 machine headers, platform data from `linux/platform_data/mfd-mcp-sa11x0.h`, MMIO helpers, the MCP core in `mcp-core.c`, and platform driver infrastructure.

## Integration Points
It is a host provider for clients using the MCP bus. Platform data passes codec-specific data through `mcp_host_add()` as the attached device platform data.

## Risks
The driver uses manual `request_mem_region()`/`ioremap()` cleanup rather than devm helpers, so error paths are important. If only one `ioremap()` succeeds, the error path calls `iounmap()` on both pointers; current kernel helpers generally tolerate null poorly depending on architecture. Read timeout returns a negative error value cast as unsigned register data. The file comments say the driver needs reworking.

## Test and Build Signals
Build requires SA11x0 platform support and MCP core. Runtime checks include memory resource acquisition, `mcp0` registration, register read/write completion bits, and suspend/resume register restoration.
