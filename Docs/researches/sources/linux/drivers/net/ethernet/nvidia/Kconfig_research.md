# Research: sources/linux/drivers/net/ethernet/nvidia/Kconfig

## Purpose
This Kconfig fragment creates the NVIDIA Ethernet vendor menu and exposes the `FORCEDETH` option for NVIDIA nForce Ethernet controllers.

## Important APIs/data structures
`config NET_VENDOR_NVIDIA` is a boolean vendor-gating symbol. It defaults to `y`, depends on `PCI`, and controls whether the NVIDIA Ethernet driver questions are shown. `config FORCEDETH` is a tristate driver symbol for `forcedeth.c`; it also depends on `PCI` and can be built in, built as a module, or disabled.

## Control flow
Kconfig first evaluates `NET_VENDOR_NVIDIA`. When the platform has PCI support and the vendor symbol remains enabled, the `if NET_VENDOR_NVIDIA` block makes the `FORCEDETH` prompt visible. Selecting `FORCEDETH=m` causes the resulting module to be named `forcedeth`, matching the Makefile object rule.

## Dependencies
Both symbols depend on PCI because `forcedeth.c` is a PCI network driver. This file does not select PHYLIB or any other networking helper directly; the C file uses legacy in-driver MII handling rather than registering with the newer PHYLIB model.

## Integration points
The file integrates NVIDIA Ethernet support into the broader Ethernet vendor Kconfig hierarchy. Its `FORCEDETH` symbol is consumed by `drivers/net/ethernet/nvidia/Makefile` through `obj-$(CONFIG_FORCEDETH) += forcedeth.o`.

## Risks
The vendor gate can hide `FORCEDETH` even on systems where PCI support exists, which is standard for Ethernet vendor menus but can surprise configuration minimization workflows. Because `FORCEDETH` has only a PCI dependency, compile-time coverage depends on the driver itself correctly including any helper headers it needs across architectures. No hardware feature suboptions exist, so all supported nForce variants and module parameters are compiled together.

## Test/build signals
Configuration signals are visibility of `NET_VENDOR_NVIDIA` when `PCI=y`, visibility of `FORCEDETH` only inside the vendor block, successful built-in compilation with `CONFIG_FORCEDETH=y`, and successful module generation with `CONFIG_FORCEDETH=m` producing `forcedeth.ko`.
