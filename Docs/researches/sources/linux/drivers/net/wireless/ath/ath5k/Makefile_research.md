# Research: sources/linux/drivers/net/wireless/ath/ath5k/Makefile

## Purpose
This Makefile assembles the ath5k driver object from core hardware, MAC, PHY, EEPROM, DMA, ANI, sysfs, LED, rfkill, debug, and bus-specific source files.

## Important APIs/Data Structures
- `ath5k-y` lists core objects: capabilities, init values, EEPROM, GPIO, descriptors, DMA, queue control, PCU, PHY, reset, attach, base, LEDs, rfkill, ANI, sysfs, and mac80211 operations.
- `CFLAGS_base.o += -I$(src)` adds the local source directory to the include path for `base.o`.
- `ath5k-$(CONFIG_ATH5K_DEBUG) += debug.o` conditionally includes debug support.
- `ath5k-$(CONFIG_ATH5K_AHB) += ahb.o` and `ath5k-$(CONFIG_ATH5K_PCI) += pci.o` include the selected bus backend.
- `obj-$(CONFIG_ATH5K) += ath5k.o` connects the composed object to the kernel build.

## Control Flow
There is no runtime control flow. The Makefile defines build-time composition: Kconfig symbols select optional objects, and kbuild links selected `ath5k-y` members into `ath5k.o`.

## Dependencies
- Driven by symbols declared in the adjacent Kconfig file.
- Depends on kbuild composite-object conventions for `ath5k-y` and conditional `ath5k-*` object lists.
- The object list assumes shared headers in this directory and common ath/mac80211 kernel infrastructure.

## Integration Points
- `ani.o` brings in Adaptive Noise Immunity support declared by `ani.h`.
- `ahb.o` is compiled only when the AHB bus path is selected; `pci.o` covers PCI builds.
- `debug.o` adds debugfs and debug message support when `ATH5K_DEBUG` is enabled.

## Risks
- Missing an object in `ath5k-y` can create link failures or silently remove subsystem behavior.
- Enabling both or neither bus objects through incorrect Kconfig resolution would break probing for target hardware.
- Include-path changes around `base.o` can affect trace/header discovery.

## Test/Build Signals
- Build `CONFIG_ATH5K=y` or `m` with both PCI and ATH25/AHB configurations.
- Add debug and tracing configurations to ensure optional objects compile with the core object set.
- Link failures around `ath5k_init_ah`, bus ops, ANI symbols, or debug symbols point directly to Makefile/Kconfig integration errors.
