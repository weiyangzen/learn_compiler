# Research: sources/linux/include/linux/mfd/mcp.h

## Purpose
This header defines the MCP host/driver abstraction used by older Linux MFD-style MCP devices. It provides an operation table for bus-specific register access and clock divisors plus host allocation, registration, and driver registration APIs.

## Important APIs/Data Structures
`struct mcp` is the host object, containing module ownership, operation callbacks, a spinlock, use count, serial clock rate, read/write timeout, and attached `struct device`. `struct mcp_ops` provides `set_telecom_divisor`, `set_audio_divisor`, `reg_write`, `reg_read`, `enable`, and `disable`. Public APIs wrap these operations and manage host/driver lifetime: `mcp_host_alloc()`, `mcp_host_add()`, `mcp_host_del()`, `mcp_host_free()`, `mcp_driver_register()`, and `mcp_driver_unregister()`.

## Control Flow
An MCP host driver allocates `struct mcp`, fills its `mcp_ops`, adds it to the device model, and later deletes/frees it. An MCP client driver registers `struct mcp_driver`; its probe receives the `struct mcp *` and uses wrapper APIs for clock divisor, register, enable, and disable operations.

## Dependencies
The header includes `<linux/device.h>` and relies on kernel module, spinlock, and device-driver infrastructure. The private data model uses pointer arithmetic through `mcp_priv()`.

## Integration Points
Integration is through the Linux device model: `attached_device` carries driver data via `mcp_get_drvdata()` and `mcp_set_drvdata()`, while `struct mcp_driver.drv` embeds a standard `device_driver`. Hardware-specific MCP implementations provide the `mcp_ops` callbacks.

## Risks
`mcp_priv()` returns memory immediately after `struct mcp`, so host allocation size must reserve enough private storage. Operations are callback-driven and may require locking discipline around `use_count` and hardware enable/disable. Missing operation callbacks would fail at runtime if wrappers do not guard them.

## Test/Build Signals
Build signals are successful compilation of MCP host and client drivers against this interface. Runtime signals include host registration in the device model, client probe/remove invocation, correct register read/write behavior through callbacks, and balanced enable/disable use counts.
