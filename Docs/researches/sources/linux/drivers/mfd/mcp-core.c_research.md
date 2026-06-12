# Research: sources/linux/drivers/mfd/mcp-core.c

## Purpose
This file implements the generic Multimedia Communications Port bus layer. It provides a simple `mcp` bus type, host allocation/registration helpers, driver registration helpers, and serialized accessors for MCP controller operations.

## Important APIs and Data Structures
Public APIs include `mcp_set_telecom_divisor()`, `mcp_set_audio_divisor()`, `mcp_reg_write()`, `mcp_reg_read()`, `mcp_enable()`, `mcp_disable()`, `mcp_host_alloc()`, `mcp_host_add()`, `mcp_host_del()`, `mcp_host_free()`, `mcp_driver_register()`, and `mcp_driver_unregister()`. `mcp_bus_type` wires match, probe, and remove callbacks. `to_mcp()` and `to_mcp_driver()` convert devices and drivers to MCP-specific objects.

## Control Flow
Module init registers the `mcp` bus. Host drivers allocate an `mcp` object with extra private storage using `mcp_host_alloc()`, configure operations, then call `mcp_host_add()`. MCP client drivers register with `mcp_driver_register()`, and the bus match function currently accepts all devices. Operational calls take `mcp->lock`, dispatch to `mcp->ops`, and release the lock. `mcp_enable()` and `mcp_disable()` maintain a use count so hardware is enabled only for the first user and disabled after the last user.

## Dependencies
The file depends on the driver core, `linux/mfd/mcp.h`, spinlocks, and host-provided `struct mcp_ops` implementations.

## Integration Points
`mcp-sa11x0.c` is a host implementation that allocates an MCP host and supplies the operations used here. Codec or platform clients bind through the MCP bus and receive the host object in their probe callbacks.

## Risks
`mcp_bus_match()` always returns true, so only one attached device/driver combination is expected and driver ordering matters. `mcp_disable()` decrements `use_count` without underflow checks. Register read/write comments warn that the interface must be enabled or calls may hang, but the functions do not enforce that condition.

## Test and Build Signals
Build with MCP core and at least one host driver. Runtime signals include bus registration, `mcp0` device creation, client probe callbacks, and balanced enable/disable behavior under repeated users.
