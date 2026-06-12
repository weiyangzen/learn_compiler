# Research: sources/linux/drivers/net/ethernet/brocade/bna/Makefile

## Purpose
This Makefile assembles the BNA driver from its component objects and exposes the result as `bna.o` under Kbuild when `CONFIG_BNA` is enabled.

## Important APIs/data structures
- `obj-$(CONFIG_BNA) += bna.o` declares the driver target.
- `bna-objs` includes network-device front-end files (`bnad.o`, `bnad_ethtool.o`, `bnad_debugfs.o`), BNA datapath/control files (`bna_enet.o`, `bna_tx_rx.o`), mailbox/IOC/CEE support (`bfa_msgq.o`, `bfa_ioc.o`, `bfa_ioc_ct.o`, `bfa_cee.o`), and firmware image data (`cna_fwimg.o`).

## Control flow
Kbuild expands the `bna-objs` list into the final driver object. Runtime initialization order is determined by code, but this file defines which compilation units are linked and therefore which subsystems are available to the module.

## Dependencies
The Makefile depends on `CONFIG_BNA`, the source files named in `bna-objs`, and kernel build support for composite objects. The listed objects depend on PCI, netdev, ethtool, debugfs, firmware/IOC mailbox definitions, and Brocade CNA headers.

## Integration points
This file is the build integration point between BNA's front-end Linux driver (`bnad*`), hardware abstraction/control modules (`bna_*`), firmware communication (`bfa_*`/`bfi_*`), and embedded firmware image support.

## Risks
Object ordering can matter for built-in init references and link resolution. Removing `bfa_ioc.o`, `bfa_ioc_ct.o`, `bfa_msgq.o`, or `cna_fwimg.o` would leave core firmware boot/mailbox symbols unresolved. Adding code without updating `bna-objs` can produce dead source that never builds.

## Test/build signals
Build with `CONFIG_BNA=m` should produce `bna.ko`; `CONFIG_BNA=y` should link the same object list into the kernel. A useful smoke signal is that all BNA symbols resolve and no source file in the list is skipped by Kbuild.
