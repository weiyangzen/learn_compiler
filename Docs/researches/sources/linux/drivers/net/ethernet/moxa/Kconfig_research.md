# Research: sources/linux/drivers/net/ethernet/moxa/Kconfig

## Purpose
This Kconfig file defines the MOXA ART Ethernet vendor menu and the selectable MOXART internal Ethernet driver option.

## Important APIs/data structures
The file defines `NET_VENDOR_MOXART`, a boolean vendor gate, and `ARM_MOXART_ETHER`, a tristate driver symbol. `NET_VENDOR_MOXART` defaults to enabled only for ARM MOXART platforms, and `ARM_MOXART_ETHER` selects `NET_CORE`.

## Control flow
Kconfig evaluation first exposes the vendor menu when `(ARM && ARCH_MOXART)` is true. If `NET_VENDOR_MOXART` is enabled, the `ARM_MOXART_ETHER` prompt is visible. Selecting that symbol controls whether `moxart_ether.o` is built in, built as a module, or omitted.

## Dependencies
The configuration depends on the architecture symbols `ARM` and `ARCH_MOXART`. The driver option selects the networking core and is consumed by the local Makefile through `CONFIG_ARM_MOXART_ETHER`.

## Integration points
This file integrates the MOXART Ethernet driver into the kernel networking driver configuration hierarchy. It is normally sourced by the parent Ethernet Kconfig and paired with `drivers/net/ethernet/moxa/Makefile`.

## Risks
The architecture dependency is intentionally narrow. Relaxing it could expose a platform driver on systems that lack the MOXART register layout or device tree bindings. Removing `select NET_CORE` could produce build failures if the driver is enabled without the required networking core.

## Test/build signals
Build signals include `menuconfig` visibility only on MOXART ARM builds, correct tristate propagation for `ARM_MOXART_ETHER`, and successful built-in or module compilation of `moxart_ether.o` when the symbol is enabled.
