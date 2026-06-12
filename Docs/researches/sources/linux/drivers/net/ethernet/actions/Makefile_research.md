# Research: sources/linux/drivers/net/ethernet/actions/Makefile

## Purpose
This Makefile builds Actions Semi Ethernet driver objects selected by Kconfig.

## Important APIs/Data Structures
- `obj-$(CONFIG_OWL_EMAC) += owl-emac.o` is the only build rule in this subtree.

## Control Flow
Kbuild enters this directory when the parent Ethernet Makefile includes `actions/` through `CONFIG_NET_VENDOR_ACTIONS`. Inside the directory, `CONFIG_OWL_EMAC` controls whether `owl-emac.o` is compiled and linked built-in or as a module.

## Dependencies
The file depends on Kbuild and on `CONFIG_OWL_EMAC` from `actions/Kconfig`. It assumes `owl-emac.c` is present in the same directory.

## Integration Points
It links the Actions Kconfig driver symbol to the Owl EMAC C implementation. Parent integration comes from `drivers/net/ethernet/Makefile`.

## Risks
Any object rename or source split must be reflected here. Because the parent directory is gated by the vendor symbol, `OWL_EMAC` cannot be built unless the vendor directory is entered.

## Test/Build Signals
`CONFIG_NET_VENDOR_ACTIONS=y` with `CONFIG_OWL_EMAC=m` should produce an `owl-emac.ko` module. Built-in selection should include `owl-emac.o` in the Ethernet driver built-in objects.
