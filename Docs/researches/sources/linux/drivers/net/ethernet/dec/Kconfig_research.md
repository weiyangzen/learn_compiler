# Research: sources/linux/drivers/net/ethernet/dec/Kconfig

## Purpose

This Kconfig file defines the top-level vendor menu for Digital Equipment Inc. Ethernet devices and includes the Tulip-family configuration subtree.

## Important APIs and Data Structures

The key symbol is `NET_VENDOR_DEC`, a boolean menu gate named "Digital Equipment devices". It defaults to `y` and depends on at least one relevant bus family: `PCI`, `EISA`, or `CARDBUS`.

The file also uses a conditional `if NET_VENDOR_DEC` block to source `drivers/net/ethernet/dec/tulip/Kconfig`.

## Control Flow

Configuration flow is simple: if the system has a supported bus and the user keeps `NET_VENDOR_DEC` enabled, Kconfig presents the Tulip-family options from the child file. If disabled, the child driver prompts are skipped, but the symbol itself does not compile code directly.

## Dependencies

It depends only on Kconfig infrastructure and bus symbols. All driver-specific dependencies are delegated to `dec/tulip/Kconfig`.

## Integration Points

The file connects the global Ethernet vendor selection hierarchy to the DEC Tulip driver directory. Its selected child symbol `NET_TULIP` is consumed by `sources/linux/drivers/net/ethernet/dec/Makefile` to descend into `tulip/`.

## Risks

The vendor gate can hide all DEC/Tulip driver options even when lower-level driver dependencies are otherwise satisfied. Because it defaults to enabled, this is mainly a configurability risk for minimal builds rather than a build-break risk.

## Test and Build Signals

Configuration tests should confirm that enabling `NET_VENDOR_DEC` exposes Tulip options, disabling it hides them, and `NET_TULIP` causes the DEC Makefile to visit the Tulip subdirectory.
