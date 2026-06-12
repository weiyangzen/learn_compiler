# Research: sources/linux/drivers/net/ethernet/amazon/ena/ena_devlink.c

## Purpose

This file implements ENA devlink support. It registers a physical devlink port, exposes the generic `enable_phc` driver-init parameter, validates PHC support, and wires devlink reload to ENA device destroy/restore paths.

## Important APIs/Data Structures

- `ena_devlink_enable_phc_validate()` rejects enabling PHC when `ena_com_phc_supported()` reports no device support.
- `ena_devlink_params` contains the generic `ENABLE_PHC` driver-init parameter.
- `ena_devlink_params_get()` reads the driver-init PHC parameter and applies it through `ena_phc_enable()`.
- `ena_devlink_disable_phc_param()` forcibly stores `false` for the PHC parameter under the devlink lock.
- `ena_devlink_reload_down()` unregisters the devlink port and calls `ena_destroy_device()`.
- `ena_devlink_reload_up()` restores the device if it is not already running and reports `DRIVER_REINIT`.
- `ena_devlink_alloc()`, `ena_devlink_free()`, `ena_devlink_register()`, and `ena_devlink_unregister()` manage lifecycle.

## Control Flow

Allocation creates a devlink instance with private storage for an adapter pointer, stores the pointer, and registers parameters. Register locks devlink, registers the physical port, registers devlink, then unlocks. Reload down rejects namespace changes, unregisters the port, takes RTNL, destroys the device, and releases RTNL. Reload up takes RTNL, restores the device if needed, registers the port again, and reports the performed action on success. Unregister reverses devlink and port registration under lock; free unregisters params and frees devlink.

## Dependencies

The file depends on PCI/devlink APIs, `ena_devlink.h`, and `ena_phc.h`. It calls ENA adapter lifecycle functions and tests adapter flags declared outside this work item's source list, visible here through included headers.

## Integration Points

The ENA PCI/netdev lifecycle should allocate/register devlink during probe and unregister/free during teardown. PHC user policy flows from devlink parameters into `ena_phc_enable()`, while feature validation relies on `ena_com_phc_supported()` from `ena_com.c`.

## Risks

Reload down/up crosses devlink locking and RTNL locking while calling broader ENA destroy/restore code, so lock ordering must stay compatible with the rest of the driver. Port register/unregister is repeated across normal lifecycle and reload; double unregister/register bugs would be visible here. `ena_devlink_alloc()` returns `NULL` on param configuration failure after freeing the devlink but leaves `adapter->devlink` assigned to the freed pointer unless the caller or later code overwrites it.

## Test/Build Signals

Build requires `NET_DEVLINK` selected by Kconfig. Runtime signals include `devlink dev show`, reading/changing `enable_phc`, validation failure on unsupported PHC, reload down/up performing driver reinitialization, and clean teardown without stale devlink ports or params.
