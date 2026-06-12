# Research: sources/linux/drivers/mtd/chips/Makefile

## Purpose

`drivers/mtd/chips/Makefile` maps chip-driver Kconfig symbols to kbuild objects. It builds the chip-driver registry, generic CFI/JEDEC probing helpers, CFI utility code, individual CFI command-set drivers, and simple RAM/ROM/absent map-backed drivers.

## Important APIs and Data Structures

- `obj-$(CONFIG_MTD) += chipreg.o` builds the chip registration layer whenever MTD itself is enabled.
- `obj-$(CONFIG_MTD_CFI) += cfi_probe.o` enables CFI probing.
- `obj-$(CONFIG_MTD_CFI_UTIL) += cfi_util.o` builds shared CFI helper routines.
- Command-set mappings are `CONFIG_MTD_CFI_STAA -> cfi_cmdset_0020.o`, `CONFIG_MTD_CFI_AMDSTD -> cfi_cmdset_0002.o`, and `CONFIG_MTD_CFI_INTELEXT -> cfi_cmdset_0001.o`.
- `CONFIG_MTD_GEN_PROBE -> gen_probe.o` and `CONFIG_MTD_JEDECPROBE -> jedec_probe.o` add probing support.
- `CONFIG_MTD_RAM`, `CONFIG_MTD_ROM`, and `CONFIG_MTD_ABSENT` build `map_ram.o`, `map_rom.o`, and `map_absent.o`.

## Control Flow

Kbuild expands object lists after Kconfig resolution. `chipreg.o` follows the root `CONFIG_MTD`, while all probe helpers, command sets, and simple chip drivers are added only when their symbols are enabled. The file has no multi-object composites and delegates all policy to Kconfig.

## Dependencies

This Makefile depends on `drivers/mtd/chips/Kconfig` for symbol definitions and on the source files in the same directory. Command-set objects depend at link time on common MTD, map, and CFI utility symbols.

## Integration Points

- Parent `drivers/mtd/Makefile` descends into this directory through `obj-y += chips/`.
- Generic map drivers and probe code use `chipreg.o` and command-set modules to bind discovered flash chips.
- The CFI command-set drivers researched in this work item are built here through `CONFIG_MTD_CFI_INTELEXT` and `CONFIG_MTD_CFI_AMDSTD`.

## Risks

- Missing `cfi_util.o` selection would break command-set builds, so Kconfig `select MTD_CFI_UTIL` relationships are critical.
- `chipreg.o` is tied only to `CONFIG_MTD`; changes to chip registry linkage can affect every MTD configuration.
- Adding a command-set object without matching Kconfig visibility or probe registration can produce dead code or unresolved symbols.

## Test and Build Signals

- Enabling `CONFIG_MTD_CFI_INTELEXT` should build `cfi_cmdset_0001.o`.
- Enabling `CONFIG_MTD_CFI_AMDSTD` should build `cfi_cmdset_0002.o`.
- Enabling `CONFIG_MTD_JEDECPROBE` should build both `jedec_probe.o` and any selected compatible command sets.
- Minimal `CONFIG_MTD=y` should build `chipreg.o` even if no concrete chip driver is selected.
