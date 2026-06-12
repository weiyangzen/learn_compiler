# Research: sources/linux/drivers/net/wireless/broadcom/b43legacy/Makefile

## Purpose
The Makefile defines the object composition for the `b43legacy` kernel module. It always builds the core driver components and conditionally adds LED, debugfs, DMA, and PIO support based on Kconfig symbols.

## Important APIs and Data Structures
- `b43legacy-y` lists mandatory objects: `main.o`, `ilt.o`, `phy.o`, `radio.o`, `sysfs.o`, `xmit.o`, and `rfkill.o`.
- `b43legacy-$(CONFIG_B43LEGACY_LEDS)`, `b43legacy-$(CONFIG_B43LEGACY_DEBUG)`, `b43legacy-$(CONFIG_B43LEGACY_DMA)`, and `b43legacy-$(CONFIG_B43LEGACY_PIO)` add optional feature objects.
- `obj-$(CONFIG_B43LEGACY) += b43legacy.o` binds the composite object to the module/built-in symbol.

## Control Flow
Kbuild expands the `b43legacy-y` and conditional `b43legacy-*` variables into a single composite object. If `CONFIG_B43LEGACY` is disabled, none of the objects are linked. If enabled, optional object inclusion follows the Kconfig symbols selected by the transfer-mode and feature options.

## Dependencies
This file depends on Kbuild semantics and symbols defined by `b43legacy/Kconfig`. Source-level dependencies are resolved by the included C files and headers; the Makefile only controls object inclusion.

## Integration Points
The object list is the bridge between Kconfig feature selection and the driver code. `main.o` references optional subsystem entry points that are provided either by real objects or by static inline stubs in headers when a feature is disabled.

## Risks
Adding a reference in `main.c` without either an unconditional object or a disabled-feature stub would create unresolved symbols. Mismatches between Kconfig and object guards can build code paths for unavailable transfer modes. The file assumes core objects such as `xmit.o`, `phy.o`, and `radio.o` are always required.

## Test/Build Signals
The key build signal is successful creation of `b43legacy.o` under each transfer-mode combination: DMA-only, PIO-only, and DMA+PIO. Feature toggles should respectively add or omit `leds.o`, `debugfs.o`, `dma.o`, and `pio.o` without linker errors.
