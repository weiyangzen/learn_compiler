# Research: sources/linux/drivers/net/wireless/realtek/rtw88/Makefile

## Purpose

The `rtw88` Makefile maps Kconfig symbols to kernel module objects. It defines the core module composition, optional core additions, chip-family modules, bus-specific adapter modules, and shared transport modules for PCI, SDIO, and USB.

Its main role is to translate selected `CONFIG_RTW88_*` options into the exact `.o` files the kernel build system should compile and link.

## Important APIs and Data Structures

- `obj-$(CONFIG_RTW88_CORE) += rtw88_core.o` builds the common core module.
- `rtw88_core-y` includes common implementation files: `main.o`, `mac80211.o`, `util.o`, `debug.o`, `tx.o`, `rx.o`, `mac.o`, `phy.o`, `coex.o`, `efuse.o`, `fw.o`, `ps.o`, `sec.o`, `bf.o`, `sar.o`, and `regd.o`.
- `rtw88_core-$(CONFIG_PM) += wow.o` conditionally adds WoWLAN support.
- `rtw88_core-$(CONFIG_RTW88_LEDS) += led.o` conditionally adds LED support.
- Chip-family objects map hidden Kconfig symbols to shared modules, such as `rtw88_8822b.o`, `rtw88_8822c.o`, `rtw88_8723x.o`, `rtw88_8703b.o`, `rtw88_8723d.o`, `rtw88_8821c.o`, `rtw88_88xxa.o`, `rtw88_8821a.o`, `rtw88_8812a.o`, and `rtw88_8814a.o`.
- Adapter modules map concrete device symbols to bus-specific glue, such as `rtw88_8822be.o`, `rtw88_8822bs.o`, `rtw88_8822bu.o`, and similar PCI/SDIO/USB variants.
- Transport modules are `rtw88_pci.o`, `rtw88_sdio.o`, and `rtw88_usb.o`.

## Control Flow

The kernel build system evaluates the file as follows:

1. Kconfig sets `CONFIG_RTW88_*` symbols.
2. Enabled `obj-*` entries add module targets to the build.
3. Per-module `*-objs` and `*-y` lists determine which source objects are linked into each module target.
4. Common code is linked into `rtw88_core.o`; bus and chip modules are linked separately.
5. Device-specific modules depend on symbols selected by Kconfig so the required core, transport, and chip modules are available at load time.

The file does not express runtime flow, but it encodes the build-time composition of the driver family.

## Dependencies

- Depends on `Kconfig` symbol names staying synchronized with `obj-$(CONFIG_...)` entries.
- Depends on source files named in each object list existing in the same directory.
- `wow.o` depends on `CONFIG_PM`; `led.o` depends on `CONFIG_RTW88_LEDS`.
- Core object composition includes the listed source files `coex.o` and `bf.o`, tying the coexistence and beamforming implementation into every `RTW88_CORE` build.

## Integration Points

- Integrates directly with the kernel kbuild system.
- Integrates with `Kconfig` by consuming the symbols declared there.
- Establishes module names used by modprobe, packaging, and distribution kernel builds.
- Links shared chip table files (`*_table.o` or `*_tables.o`) with their chip implementation modules.

## Risks

- A mismatch between Kconfig and Makefile symbol names can produce silent omissions or unbuildable configurations.
- Adding a source file to core code without updating `rtw88_core-y` leaves it out of the module.
- Adding a new adapter requires both a concrete adapter object and the relevant chip/transport selection in Kconfig.
- Optional objects must have matching preprocessor guards in code, or toggling options can expose unresolved symbols.

## Test and Build Signals

- Build all concrete adapter symbols as modules to confirm object names and symbol dependencies.
- Build `RTW88_CORE=y` and `RTW88_CORE=m` configurations to catch built-in/module linkage issues.
- Toggle `CONFIG_PM` and `CONFIG_RTW88_LEDS` to verify optional `wow.o` and `led.o` integration.
- A successful `M=drivers/net/wireless/realtek/rtw88` style module build is the primary signal for this file.

