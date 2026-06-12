# Research: sources/linux/drivers/net/dsa/b53/Makefile

## Purpose
This Makefile maps B53 Kconfig symbols to the common B53 implementation and each transport-specific access driver.

## Important APIs/data structures
It uses Kbuild `obj-$(CONFIG_B53)` and related entries. `b53_common.o` is compiled for `CONFIG_B53`; `b53_spi.o`, `b53_mdio.o`, `b53_mmap.o`, `b53_srab.o`, and `b53_serdes.o` are compiled when their corresponding bus or SerDes symbols are enabled.

## Control flow
Kbuild enters this directory from the parent DSA Makefile. It evaluates each config-controlled object line and includes the selected object in the built-in archive or module set according to whether the symbol is `y` or `m`.

## Dependencies
The file depends on B53 Kconfig symbols and on the source files of the same basename. The selected backend objects depend on symbols such as `SPI`, MDIO, `HAS_IOMEM`, platform devices, and optional SerDes support through Kconfig.

## Integration points
All backend objects are built as peers to the common library and use the common exported API from `b53_priv.h`/`b53_common.c`. The Makefile is the final link between `B53_*` config choices and actual driver code.

## Risks
If a backend object is enabled without `b53_common.o`, symbols such as `b53_switch_register` would be unresolved; the Kconfig dependency on `B53` prevents that. If new B53 files are added without matching entries, code can become unreachable even if Kconfig exposes it.

## Test/build signals
The main signal is successful Kbuild resolution for all combinations: common-only, each backend alone, multiple backends together, and SRAB with and without SerDes. Module builds should create separate backend modules matching selected symbols.
