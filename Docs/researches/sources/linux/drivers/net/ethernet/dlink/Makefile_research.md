# Research: sources/linux/drivers/net/ethernet/dlink/Makefile

## Purpose
`Makefile` connects D-Link Ethernet Kconfig symbols to the actual driver objects built by kbuild. It is intentionally small: it adds DL2000-family and Sundance-family object files when their configuration symbols are enabled.

## Important APIs/Data Structures
The important kbuild assignments are `obj-$(CONFIG_DL2K) += dl2k.o` and `obj-$(CONFIG_SUNDANCE) += sundance.o`. These conditional object lists are the Makefile's only build data.

## Control Flow
During kbuild evaluation, `CONFIG_DL2K=y` adds `dl2k.o` to the built-in object list, `CONFIG_DL2K=m` builds it as a module, and an unset value omits it. The same pattern applies to `CONFIG_SUNDANCE` and `sundance.o`. This file has no procedural shell logic.

## Dependencies
The Makefile depends on the symbols defined in the sibling `Kconfig`. It assumes driver source files for `dl2k.o` and `sundance.o` exist in the same directory and that any lower-level dependencies such as PCI, CRC32, and MII are already handled by Kconfig.

## Integration Points
The file is the build-side counterpart to `sources/linux/drivers/net/ethernet/dlink/Kconfig`. It integrates with the parent network Ethernet build only when this directory is descended into by kbuild. It does not mention `SUNDANCE_MMIO` directly because that option affects Sundance compilation rather than object selection.

## Risks
The main risk is symbol/object drift: if Kconfig symbols are renamed or driver object names change, this Makefile would silently omit or fail to build the intended driver. Another risk is assuming optional feature symbols need object entries; `SUNDANCE_MMIO` correctly does not add a separate object here.

## Test/Build Signals
Build signals are visible in kbuild output: enabling `CONFIG_DL2K` should compile/link `dl2k.o`, and enabling `CONFIG_SUNDANCE` should compile/link `sundance.o`. Configuration matrix checks should cover `y`, `m`, and unset values for both symbols and confirm that `SUNDANCE_MMIO` changes driver compilation without creating a new object target.
