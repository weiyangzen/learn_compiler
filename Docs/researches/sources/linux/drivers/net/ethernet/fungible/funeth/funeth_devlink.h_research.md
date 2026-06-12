# Research: sources/linux/drivers/net/ethernet/fungible/funeth/funeth_devlink.h

## Purpose
`funeth_devlink.h` is the small public header that connects the Fungible Ethernet driver to the kernel devlink subsystem. It declares allocation, release, registration, and unregistration helpers used by the PCI/netdev setup path without exposing the implementation details.

## Important APIs/Data Structures
- `struct devlink *fun_devlink_alloc(struct device *dev)` allocates a devlink instance associated with a Linux device.
- `void fun_devlink_free(struct devlink *devlink)` releases the devlink object.
- `void fun_devlink_register(struct devlink *devlink)` publishes the devlink object to userspace.
- `void fun_devlink_unregister(struct devlink *devlink)` removes it before teardown.
- The only included external type is `struct devlink` from `<net/devlink.h>`.

## Control Flow
This header has no executable control flow. Its declarations support a lifecycle pattern: allocate devlink before enabling the device, register it after ports and service work are ready, unregister it before driver shutdown, and free it after device resources are disabled.

## Dependencies
- Depends directly on the kernel devlink API.
- Relies on `struct device` from kernel device infrastructure through the function signatures.
- The implementation is expected elsewhere in the Fungible driver, while `funeth_main.c` consumes these declarations during PCI probe and remove paths.

## Integration Points
- `funeth_probe()` allocates devlink before initializing the Fungible device and registers it after ports are created.
- `funeth_remove()` unregisters and frees the devlink instance after stopping service work and destroying ports.
- `fun_dl_port_register()` in `funeth_main.c` registers per-netdev devlink ports against the devlink returned by `priv_to_devlink()`.

## Risks
- Devlink lifecycle ordering matters: registering too early can expose incomplete ports, while freeing before port unregistration would leave dangling devlink state.
- The header does not encode ownership rules; callers must preserve the allocate/register/unregister/free ordering.
- Build failures will appear if devlink API signatures change or if the implementation is omitted from the driver build.

## Test/Build Signals
- Compile coverage should verify all four declared functions are defined exactly once and linked into the Fungible Ethernet module.
- Probe/remove testing should check devlink object creation, devlink port registration, and clean teardown.
- `devlink dev` and `devlink port` userspace visibility are useful runtime signals for correct integration.
