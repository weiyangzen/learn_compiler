# Research: sources/linux/drivers/net/wireless/ath/ath9k/Makefile

## Purpose

This Makefile maps ath9k Kconfig symbols to kernel objects. It builds the main ath9k driver, shared ath9k hardware library, shared ath9k common library, USB HTC driver, and optional EEPROM-less PCI loader. It is the compilation manifest that turns the Kconfig feature matrix into concrete object lists.

## Important APIs/Data Structures

- `ath9k-y` lists the core full-MAC driver objects: beacon, GPIO, init, main, receive, transmit, link, antenna, and channel handling.
- `ath9k-$(CONFIG_...)` appends optional main-driver objects for Bluetooth coexistence, PCI, AHB, DFS, TX99, WoW, hardware RNG, debugfs, and station statistics.
- `obj-$(CONFIG_ATH9K) += ath9k.o` emits the main ath9k module or built-in object.
- `ath9k_hw-y` lists the shared hardware support objects, including AR9002/AR9003 hardware, PHY, calibration, EEPROM, ANI, MAC, and PAPRD code.
- `obj-$(CONFIG_ATH9K_HW) += ath9k_hw.o` emits the shared hardware module/object.
- `ath9k_common-y` and `ath9k_common-$(CONFIG_...)` define common ath9k/ath9k_htc objects plus optional debug and spectral support.
- `ath9k_htc-y` and `ath9k_htc-$(CONFIG_...)` define the USB HTC driver object list.

## Control Flow

The Makefile has no runtime flow. Build flow is controlled by kbuild expansion: each `obj-$(CONFIG_SYMBOL)` and `<module>-$(CONFIG_SYMBOL)` appends objects when the corresponding Kconfig symbol is `y` or `m`. The final link groups are `ath9k.o`, `ath9k_hw.o`, `ath9k_common.o`, `ath9k_htc.o`, and optionally `ath9k_pci_owl_loader.o`.

## Dependencies

The Makefile depends on Kconfig symbols declared in the ath9k Kconfig file and broader kernel configuration. It assumes the listed `.c` files exist in the same directory and that kbuild provides compound-object rules for `<name>-y` and `<name>-$(CONFIG_*)` variables.

## Integration Points

This file is the build integration point for listed source files in this work item: `ahb.c` is included only with `CONFIG_ATH9K_AHB`, `ani.c` is always part of `ath9k_hw-y`, and `antenna.c` is always part of `ath9k-y`. It also connects `Kconfig` options to optional subsystems such as debugfs, DFS, WoW, RNG, dynamic ACK, Bluetooth coexistence, spectral scan, and USB HTC.

## Risks

- Object lists must remain synchronized with Kconfig dependencies; adding an object without its required feature guard can break builds.
- Shared objects in `ath9k_hw-y` and `ath9k_common-y` are used by multiple driver variants, so dependency drift can affect both PCI/AHB and HTC builds.
- Optional objects can introduce unresolved symbols if their Kconfig dependencies do not match the APIs they call.
- The trailing continuation after `common-beacon.o` relies on kbuild parsing and should be preserved carefully during edits.

## Test/Build Signals

Build signals include successful `CONFIG_ATH9K=m/y`, `CONFIG_ATH9K_HTC=m/y`, and combinations of `ATH9K_AHB`, `ATH9K_PCI`, debugfs, WoW, DFS, RNG, spectral, PC OEM, dynamic ACK, and Bluetooth coexistence. The expected artifact names are `ath9k`, `ath9k_hw`, `ath9k_common`, `ath9k_htc`, and optionally `ath9k_pci_owl_loader`.
