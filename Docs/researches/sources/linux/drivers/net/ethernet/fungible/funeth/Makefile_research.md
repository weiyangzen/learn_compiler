# Research: sources/linux/drivers/net/ethernet/fungible/funeth/Makefile

## Purpose
Defines the kbuild recipe for the Fungible Ethernet driver module/object.

## Important APIs/Data Structures
- `ccflags-y += -I$(src)/../funcore -I$(src)` makes core and local headers available.
- `obj-$(CONFIG_FUN_ETH) += funeth.o` ties the driver to its Kconfig symbol.
- `funeth-y` links `funeth_main.o`, `funeth_rx.o`, `funeth_tx.o`, `funeth_devlink.o`, and `funeth_ethtool.o`.
- `funeth-$(CONFIG_TLS_DEVICE) += funeth_ktls.o` conditionally adds kTLS offload support.

## Control Flow
When `CONFIG_FUN_ETH` is enabled, kbuild compiles the listed objects into `funeth.o`. If TLS device offload is enabled, kbuild also compiles and links `funeth_ktls.o`.

## Dependencies
Depends on `FUN_ETH` Kconfig, `FUN_CORE` headers in `../funcore`, netdevice/devlink support, and optional TLS device support.

## Integration Points
This file makes `funeth_devlink.c` part of the Ethernet driver and exposes local headers such as `funeth.h` and `fun_port.h` to the rest of the driver objects.

## Risks
The listed source set extends beyond this work item, so the visible headers must remain compatible with objects not researched here. Missing include flags would break access to `fun_dev.h`, `fun_queue.h`, and `fun_hci.h`. Optional TLS object linkage must match Kconfig's dependency expression.

## Test/Build Signals
With `CONFIG_FUN_ETH=m/y`, kbuild should compile all five base objects and link `funeth.o`. With `CONFIG_TLS_DEVICE=y/m` as appropriate, `funeth_ktls.o` should be included and unresolved TLS references should not appear.
