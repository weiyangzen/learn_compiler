# Research: sources/linux/drivers/net/wireless/ralink/rt2x00/Makefile

## Purpose
This Makefile maps rt2x00 Kconfig symbols to shared library objects and concrete Ralink driver modules.

## Important APIs/data structures
- `rt2x00lib-y` always includes core library objects: `rt2x00dev.o`, `rt2x00mac.o`, `rt2x00config.o`, `rt2x00queue.o`, and `rt2x00link.o`.
- Conditional library pieces add debugfs, crypto, firmware, and LED support.
- Object rules build shared libraries: `rt2x00lib.o`, `rt2x00mmio.o`, `rt2x00pci.o`, `rt2x00usb.o`, `rt2800lib.o`, and `rt2800mmio.o`.
- Driver object rules build `rt2400pci.o`, `rt2500pci.o`, `rt61pci.o`, `rt2800pci.o`, `rt2500usb.o`, `rt73usb.o`, `rt2800usb.o`, and `rt2800soc.o`.

## Control flow
Kbuild first assembles `rt2x00lib.o` from its component list and conditionally includes optional pieces based on feature configs. It then builds shared bus/chip libraries and individual driver objects according to their selected `CONFIG_*` symbols.

## Dependencies
This file depends on the config symbols declared in `rt2x00/Kconfig` and on the listed `.c` files existing in the same directory. It relies on Kbuild composite-object syntax for `rt2x00lib-y`.

## Integration points
- `ralink/Makefile` enters this directory when `CONFIG_RT2X00` is enabled.
- PCI driver files such as `rt2400pci.c` and `rt2500pci.c` depend on `rt2x00lib`, `rt2x00mmio`, and `rt2x00pci` objects selected by Kconfig.
- Optional debugfs/crypto/firmware/LED code is linked only when the matching feature symbol is enabled.

## Risks
- Missing an object in `rt2x00lib-y` can produce link errors for all drivers.
- Kconfig/Makefile symbol drift can build incomplete modules or skip expected drivers.
- Optional object ordering and built-in vs module combinations should remain compatible with Kbuild dependency resolution.

## Test/build signals
- `make M=drivers/net/wireless/ralink/rt2x00` with selected configs should build the expected modules.
- Allmodconfig should exercise all object rules.
- Minimal configs selecting only one PCI driver should still link the required common, MMIO, and PCI helper objects.
