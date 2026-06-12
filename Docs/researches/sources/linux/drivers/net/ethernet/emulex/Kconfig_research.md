# Research: sources/linux/drivers/net/ethernet/emulex/Kconfig

## Purpose

This Kconfig file defines the top-level Emulex Ethernet vendor menu gate. It lets kernel configuration users enable or hide Emulex-specific Ethernet driver options and sources the be2net driver configuration when the vendor gate is enabled.

## Important APIs/data structures

- `config NET_VENDOR_EMULEX` is a boolean vendor selector named "Emulex devices".
- The symbol defaults to `y` but depends on `PCI`.
- The `if NET_VENDOR_EMULEX` block sources `drivers/net/ethernet/emulex/benet/Kconfig`.

## Control flow

Kconfig evaluation first checks whether PCI support is available. If `NET_VENDOR_EMULEX` is visible and enabled, configuration proceeds into the nested `benet/Kconfig` file. If disabled, the configurator skips the Emulex-specific driver questions without directly changing compiled objects on its own.

## Dependencies

The only explicit dependency is `PCI`. The file depends on the nested `drivers/net/ethernet/emulex/benet/Kconfig` path being present and valid. Build output is indirectly controlled by symbols defined in that nested file, especially `BE2NET`.

## Integration points

This file integrates with the kernel networking Kconfig hierarchy as the vendor-level selector for Emulex Ethernet devices. It connects top-level vendor selection to the be2net NIC driver configuration.

## Risks

Because this symbol is a visibility gate rather than a direct object selector, users may misunderstand the effect of disabling it: it hides downstream choices. If the source path changes or `NET_VENDOR_EMULEX` dependency logic diverges from child driver dependencies, configuration menus can become inconsistent. The default `y` keeps the menu visible in PCI builds, so downstream defaults matter for actual compile coverage.

## Test/build signals

Configuration signals include `NET_VENDOR_EMULEX` appearing only when `PCI` is enabled and `BE2NET` options appearing only inside the enabled vendor block. Build signals are indirect: enabling `BE2NET` through the sourced file should cause the Emulex Makefile hierarchy to descend into `benet/`.
