# Research: sources/linux/drivers/net/ethernet/brocade/bna/Kconfig

## Purpose
This Kconfig file defines the BNA driver option for QLogic BR-series 1010/1020/1860 10Gb CEE-capable Ethernet adapters.

## Important APIs/data structures
- `config BNA` is a tristate driver symbol.
- The prompt is "QLogic BR-series 1010/1020/1860 10Gb Ethernet Driver support".
- It depends on `PCI`.
- Help text states that selecting module mode builds a module named `bna`.

## Control flow
The file contributes declarative configuration. If `BNA=y`, Kbuild links the driver into the kernel. If `BNA=m`, Kbuild builds `bna.ko`. If unset, none of the BNA implementation objects are compiled.

## Dependencies
The explicit dependency is PCI, matching the driver's use of PCI device discovery and BAR/MMIO resources. Visibility also depends on the parent `NET_VENDOR_BROCADE` gate.

## Integration points
The symbol is consumed by `drivers/net/ethernet/brocade/Makefile` and `drivers/net/ethernet/brocade/bna/Makefile`. Runtime integration is through PCI probing and the Linux netdev stack once the module is present.

## Risks
The help text and supported device list must remain aligned with the PCI IDs handled by the implementation. If dependencies omit required subsystems, invalid configurations may reach compile time; if they are too strict, valid platforms may not see the driver.

## Test/build signals
Configuration tests should check `BNA=m` and `BNA=y` paths. Build signals include successful generation of the `bna` module/built-in object and successful references to PCI, netdev, debugfs, ethtool, IOC, CEE, and firmware-image objects.
