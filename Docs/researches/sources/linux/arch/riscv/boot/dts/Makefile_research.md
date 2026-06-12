# Research: sources/linux/arch/riscv/boot/dts/Makefile

## Purpose
This DTS Makefile is the top-level dispatcher for RISC-V device-tree builds. It does not list DTBs directly; it delegates to vendor subdirectories.

## Important APIs/data structures
Its only substantive data is the ordered `subdir-y += ...` list covering `allwinner`, `andes`, `anlogic`, `canaan`, `eswin`, `microchip`, `renesas`, `sifive`, `sophgo`, `spacemit`, `starfive`, `tenstorrent`, and `thead`.

## Control flow
Kbuild descends into every listed subdirectory during the DT build phase, and each subdirectory Makefile decides which DTBs are active based on Kconfig symbols.

## Dependencies
It depends on the standard DT/Kbuild recursion model and on the presence of those vendor directories.

## Integration points
This file links the arch boot build with vendor board definitions. It is the root from which all RISC-V architecture DTBs become visible to `make dtbs` and boot-image packaging.

## Risks
A missing or stale subdirectory entry silently hides a vendor’s DTBs from the build. Ordering rarely matters semantically, but directory coverage does.

## Test/build signals
Signals are that `make dtbs` walks every expected vendor subtree and that enabling a SoC actually yields DTB outputs from the corresponding subdirectory.
