# Research: sources/linux/drivers/net/ethernet/broadcom/bnge/Makefile

## Purpose
This Makefile defines how the Broadcom ThorUltra `bng_en` Ethernet driver is built when `CONFIG_BNGE` is enabled.

## Important APIs/Data Structures
- `obj-$(CONFIG_BNGE) += bng_en.o` selects the module or built-in object.
- `bng_en-y` composes the driver from core, devlink, HWRM, resource, netdevice, ethtool, auxiliary RDMA, TX/RX, and link-management objects.

## Control Flow
There is no runtime control flow. Build-time composition links the listed objects into one `bng_en` driver image.

## Dependencies
- Driven by the `CONFIG_BNGE` Kconfig symbol.
- Requires all listed source objects to compile together and resolve internal symbols such as HWRM helpers, resource management, netdevice setup, ethtool setup, auxiliary device handling, and TX/RX logic.

## Integration Points
- Connects the PCI-facing `bnge_core.o` with support modules for devlink, firmware communication, netdevice operations, RDMA auxiliary exposure, and packet IO.
- The resulting object provides the `bng_en` driver named by `DRV_NAME`.

## Risks
- Omitting an object from `bng_en-y` can produce link failures or missing runtime features.
- Object order is usually not semantically important here, but all modules must agree on shared internal headers and exported symbols.

## Test/Build Signals
- A build with `CONFIG_BNGE=y` or `CONFIG_BNGE=m` should compile all listed objects and produce the `bng_en` driver without unresolved symbols.
