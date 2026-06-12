# Research: sources/linux/drivers/net/ethernet/wangxun/txgbe/Makefile

## Purpose
This Makefile defines the Wangxun 10/25/40GbE PF driver module build.

## important APIs/data structures
The key build entries are `obj-$(CONFIG_TXGBE) += txgbe.o` and `txgbe-objs`, which links main, hardware, PHY, IRQ, flow director, ethtool, and AML support objects into the module.

## control flow
Kbuild includes `txgbe.o` only when `CONFIG_TXGBE` is enabled. Object ordering ensures all local implementation files become part of the single module.

## Dependencies
The module depends on local files `txgbe_main.o`, `txgbe_hw.o`, `txgbe_phy.o`, `txgbe_irq.o`, `txgbe_fdir.o`, `txgbe_ethtool.o`, and `txgbe_aml.o`, plus shared libwx objects selected elsewhere.

## integration points
This file is the build integration point for the PF driver’s PCI lifecycle, hardware reset, PHY/phylink, interrupt domain, flow director, ethtool, and AML module-detection support.

## Risks
The listed files include `txgbe_phy.o`, whose source was outside this work item; reports here do not analyze it. Missing an object would cause unresolved symbols for probe, IRQ, FDIR, ethtool, or PHY setup.

## test/build signals
Successful kernel/module build with `CONFIG_TXGBE=y` or `m` should produce `txgbe.o`/`txgbe.ko` from the listed objects.
