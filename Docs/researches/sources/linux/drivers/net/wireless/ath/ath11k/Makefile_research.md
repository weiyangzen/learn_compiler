# Research: sources/linux/drivers/net/wireless/ath/ath11k/Makefile

## Purpose

`Makefile` defines how the ath11k driver is built from core, optional feature, and bus-specific objects. It maps Kconfig symbols to the `ath11k.o` core module and separate AHB and PCI transport modules.

## Important APIs and data structures

The main build target is `obj-$(CONFIG_ATH11K) += ath11k.o`. The composite `ath11k-y` list contains the core driver objects: `core.o`, HAL RX/TX and common HAL, WMI, MAC, regulatory, HTC, QMI, data path TX/RX/common, debug, copy engine, peer, destination-buffer-ring, hardware description, PCI common code, firmware handling, and P2P.

Feature-specific additions use standard kbuild conditional object syntax: `ath11k-$(CONFIG_ATH11K_DEBUGFS)` adds debugfs files, `ath11k-$(CONFIG_NL80211_TESTMODE)` adds `testmode.o`, `ath11k-$(CONFIG_ATH11K_TRACING)` adds `trace.o`, `ath11k-$(CONFIG_THERMAL)` adds `thermal.o`, `ath11k-$(CONFIG_ATH11K_SPECTRAL)` adds `spectral.o`, `ath11k-$(CONFIG_PM)` adds `wow.o`, `ath11k-$(CONFIG_DEV_COREDUMP)` adds `coredump.o`, and `ath11k-$(CONFIG_ATH11K_CFR)` adds `cfr.o`.

Bus modules are separate composite targets: `obj-$(CONFIG_ATH11K_AHB) += ath11k_ahb.o` with `ath11k_ahb-y += ahb.o`, and `obj-$(CONFIG_ATH11K_PCI) += ath11k_pci.o` with `ath11k_pci-y += mhi.o pci.o`. `CFLAGS_trace.o := -I$(src)` adds the source directory to trace object compilation so the tracing framework can locate `trace.h`.

## Control flow

At build time, kbuild evaluates each `CONFIG_*` symbol and appends matching objects to the appropriate composite module. The core `ath11k.o` is assembled from the always-included `ath11k-y` objects plus optional objects selected by feature symbols. Bus modules are assembled only when their bus Kconfig symbols are enabled.

This split means common driver logic lives in `ath11k.o`, while hardware discovery and transport-specific attachment live in `ath11k_ahb.o` or `ath11k_pci.o`. PM support controls whether WoW support is compiled into the core module.

## Dependencies

The Makefile depends on Kconfig symbols defined in the companion `Kconfig` file and elsewhere in the kernel, including `CONFIG_ATH11K`, `CONFIG_ATH11K_AHB`, `CONFIG_ATH11K_PCI`, `CONFIG_ATH11K_DEBUGFS`, `CONFIG_NL80211_TESTMODE`, `CONFIG_ATH11K_TRACING`, `CONFIG_THERMAL`, `CONFIG_ATH11K_SPECTRAL`, `CONFIG_PM`, `CONFIG_DEV_COREDUMP`, and `CONFIG_ATH11K_CFR`.

Object dependencies are implicit through source includes and symbol references. For example, `wmi.o`, `qmi.o`, `htc.o`, `ce.o`, and data path objects must be in the core because many other ath11k files call across those layers. The PCI module includes both `mhi.o` and `pci.o`, matching the Kconfig PCI selections for MHI and QRTR infrastructure.

## Integration points

This file is the direct bridge between configuration and compiled driver behavior. Enabling PM integrates `wow.o`; enabling debugfs integrates debugfs command/status surfaces; enabling tracing compiles tracepoints with an include path for `trace.h`; enabling bus symbols creates loadable bus frontends that depend on the core ath11k module.

The Makefile also documents module boundaries. Core logic is not duplicated in bus modules, and bus modules do not include feature objects directly. That boundary matters for module loading, symbol exports, and avoiding feature code in unsupported configurations.

## Risks

Missing an object from `ath11k-y` can cause link failures or runtime missing functionality if the object provides init hooks called by another core file. Adding optional objects under the wrong Kconfig symbol can break minimal builds or expose code without required subsystem support.

The `trace.o` custom include flag is easy to lose during refactors, but tracing builds rely on it to find `trace.h`. PM-gated WoW support also means any unconditional references to ath11k WoW symbols from always-built objects must be protected by corresponding configuration guards.

## Test and build signals

Build verification should cover `CONFIG_ATH11K=m` with no bus modules, with AHB, with PCI, and with both bus modules where supported. Optional-feature builds should separately check debugfs, testmode, tracing, thermal, spectral, PM/WoW, coredump, and CFR combinations.

Expected module outputs are `ath11k.o` or `ath11k.ko` for the core, `ath11k_ahb.ko` for AHB when enabled as a module, and `ath11k_pci.ko` for PCI when enabled as a module. A tracing-enabled build should compile `trace.o` without missing `trace.h`; a PM-enabled build should include `wow.o` in the core composite.
