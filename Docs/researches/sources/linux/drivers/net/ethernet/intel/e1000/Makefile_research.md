# Research: sources/linux/drivers/net/ethernet/intel/e1000/Makefile

## Purpose
This Makefile defines how the legacy Intel PRO/1000 `e1000` Ethernet driver is built by Kbuild. It maps the `CONFIG_E1000` kernel configuration symbol to the `e1000.o` driver object and lists the constituent source objects that are linked into that module or built-in object.

## Important APIs/Data Structures
There are no C APIs or runtime data structures in this file. The important Kbuild variables are `obj-$(CONFIG_E1000)` and `e1000-y`.

`obj-$(CONFIG_E1000) += e1000.o` tells Kbuild to include the driver object when `CONFIG_E1000` is enabled. If the config is built as a module, the result is a module; if built in, it is linked into the kernel image.

`e1000-y := e1000_main.o e1000_hw.o e1000_ethtool.o e1000_param.o` declares that `e1000.o` is a composite object made from the main netdev/PCI driver logic, hardware access layer, ethtool support, and parameter/options logic.

## Control Flow
The file has build-time control flow only. Kbuild evaluates the `CONFIG_E1000` expansion to decide whether `e1000.o` participates in the build. If enabled, Kbuild compiles the four listed `.c` files to `.o` files and links them into the composite `e1000.o` object.

No conditional per-object fragments are present here. All four component objects are always part of the driver when `CONFIG_E1000` selects this Makefile entry.

## Dependencies
The Makefile depends on the kernel Kbuild system and the `CONFIG_E1000` configuration symbol. The component list implies source-level dependencies among `e1000_main.c`, `e1000_hw.c`, `e1000_ethtool.c`, and `e1000_param.c`, with shared declarations expected through headers such as `e1000.h` and `e1000_hw.h`.

The SPDX and copyright comments identify the file as GPL-2.0 and Intel-authored, matching the surrounding driver source.

## Integration Points
The Makefile integrates the e1000 driver directory into the parent networking driver build. Its main integration point is the object name `e1000.o`, which must match module metadata and symbols emitted by the component sources.

Within the listed work item, this Makefile directly integrates `e1000_ethtool.o` into the driver and indirectly relies on `e1000.h` for common declarations used by those component files.

## Risks
Changing the `e1000-y` list can silently remove a functional area from the driver. Dropping `e1000_ethtool.o` would remove `e1000_set_ethtool_ops()` and related ethtool support; dropping `e1000_hw.o` or `e1000_main.o` would break core symbols; dropping `e1000_param.o` would break option handling.

Renaming `e1000.o` or altering the `CONFIG_E1000` binding would affect module naming and Kconfig integration. Adding conditional objects would need corresponding symbol availability and build coverage for both built-in and module configurations.

## Test/Build Signals
The primary build signal is a kernel build with `CONFIG_E1000=y` and/or `CONFIG_E1000=m`. Successful compilation should produce the composite `e1000.o` from `e1000_main.o`, `e1000_hw.o`, `e1000_ethtool.o`, and `e1000_param.o`.

A link failure for symbols declared in `e1000.h`, such as `e1000_set_ethtool_ops()` or `e1000_check_options()`, would indicate that the object list or header/source contract is inconsistent.
