# Research: sources/linux/drivers/net/phy/mdio_devres.c

## Purpose

This file provides device-managed resource helpers for MDIO bus allocation and registration. It lets MDIO controller drivers allocate `struct mii_bus` instances and register them with cleanup automatically tied to the parent device's devres lifecycle.

## Important APIs and Data Structures

- `struct mdiobus_devres` stores the managed `struct mii_bus *`.
- `devm_mdiobus_alloc_size()` wraps `mdiobus_alloc_size()` and registers a devres action that calls `mdiobus_free()`.
- `__devm_mdiobus_register()` wraps `__mdiobus_register()` and registers a devres action that calls `mdiobus_unregister()`.
- `__devm_of_mdiobus_register()` does the same for `__of_mdiobus_register()` when `CONFIG_OF_MDIO` is enabled.
- `mdiobus_devres_match()` matches devres records by bus pointer and is used to ensure registration is only applied to a bus allocated by the managed allocator.

## Control Flow

Managed allocation calls `devres_alloc()` for a free action, allocates the bus, stores it in the devres record, and attaches the record to the parent device. If allocation fails at either layer, it releases partial resources and returns NULL.

Managed registration first verifies that a matching managed allocation record exists for the bus. It then allocates a second devres record for unregister, calls the underlying registration function, and on success stores the bus pointer and adds the unregister record. On registration failure, it frees only the unregister devres record; the allocation record remains responsible for eventual `mdiobus_free()`.

The OF variant follows the same pattern but invokes `__of_mdiobus_register()` with the supplied device node.

## Dependencies

The file depends on driver-core devres APIs, phylib MDIO bus allocation/registration APIs, and OF MDIO APIs when enabled. It includes `<linux/of_mdio.h>` for the OF-managed path and `<linux/phy.h>` for `struct mii_bus`.

## Integration Points

- Platform or other device drivers that host MDIO buses use `devm_mdiobus_alloc_size()` plus `devm_mdiobus_register()` wrappers to simplify probe/remove cleanup.
- OF MDIO controller drivers use the OF wrapper to parse child nodes and still get automatic unregister on detach.
- The helpers preserve the normal MDIO bus provider lifecycle while reducing manual error-path code in controller drivers.

## Risks

- Managed registration intentionally requires the bus to have been allocated by `devm_mdiobus_alloc_size()` for the same device. Passing a manually allocated bus returns `-EINVAL`.
- Devres action ordering matters: unregister and free records are separate resources. Code should avoid manually unregistering/freeing a bus that is still devres-managed unless it also removes the devres entries.
- The OF wrapper is only available when `CONFIG_OF_MDIO` is enabled; callers need the matching Kconfig dependency or conditional code.

## Test and Build Signals

Build signals include exported managed helper symbols and successful compilation with and without `CONFIG_OF_MDIO`. Runtime signals include automatic bus unregister/free on parent driver detach, clean probe failure unwinding after registration errors, `-EINVAL` when trying to managed-register a non-devm bus, and no MDIO bus state warnings during devres cleanup.
