# Research: sources/linux/drivers/net/ethernet/fungible/funeth/Kconfig

## Purpose
Defines the Kconfig option for the Fungible Ethernet driver.

## Important APIs/Data Structures
- `config FUN_ETH` is a tristate prompt labeled `Fungible Ethernet device driver`.
- It depends on `PCI_MSI`.
- It depends on `TLS && TLS_DEVICE || TLS_DEVICE=n`, allowing builds when TLS_DEVICE is disabled or when TLS support is present.
- It selects `NET_DEVLINK` and `FUN_CORE`.

## Control Flow
When selected as built-in or module, Kconfig enables the core service module and devlink support, then the `funeth` Makefile builds the Ethernet driver objects. The help text states the module name is `funeth`.

## Dependencies
Direct dependencies are PCI MSI and compatible TLS/TLS_DEVICE configuration. It also selects the local Fungible core and netdev devlink support used by `funeth_devlink.c` and `funeth.h`.

## Integration Points
Included from the top-level Fungible Kconfig under `NET_VENDOR_FUNGIBLE`. Feeds `sources/linux/drivers/net/ethernet/fungible/funeth/Makefile`.

## Risks
The TLS dependency expression is subtle; changes can accidentally make TLS offload builds impossible or allow unresolved TLS symbols. Because `FUN_CORE` is selected here, disabling or weakening that select would break references to exported core services.

## Test/Build Signals
Menuconfig should expose `FUN_ETH` only when the vendor menu is enabled and PCI MSI is available. `CONFIG_FUN_ETH=m` should build a `funeth` module and a compatible `funcore` dependency, with optional kTLS object inclusion controlled by `CONFIG_TLS_DEVICE`.
