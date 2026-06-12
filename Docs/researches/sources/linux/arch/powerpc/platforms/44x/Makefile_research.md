# Research: sources/linux/arch/powerpc/platforms/44x/Makefile

## Purpose
Build manifest for the 44x platform directory. It selects common infrastructure and board-specific objects based on Kconfig symbols.

## Important APIs/Data Structures
- Unconditional objects: `misc_44x.o`, `machine_check.o`, `uic.o`, `soc.o`.
- Conditional objects for power-save (`idle.o` versus `cpm.o`), boards (`ebony.o`, `sam440ep.o`, `warp.o`, `canyonlands.o`, `ppc476.o`, `fsp2.o`), PCI (`pci.o`), MSI (`hsta_msi.o`), and GPIO (`gpio.o`).

## Control Flow
- Make evaluates `CONFIG_*` guards to determine which translation units enter the final build.
- `idle.o` is omitted when `CONFIG_PPC4xx_CPM=y`, because CPM supplies alternate power-management logic.

## Dependencies
- Consumes symbols from `platforms/44x/Kconfig`.
- Feeds into the kernel kbuild system.

## Integration Points
- This file is the bridge between 44x Kconfig policy and actual compiled code paths.
- Determines whether board support is implemented by standalone board files or generic helpers.

## Risks
- A wrong object list can create duplicate functionality, such as conflicting idle paths, or omit required board code.
- Shared objects like `ppc476.o` serve multiple boards, so symbol gating matters.

## Test/Build Signals
- Build signal is whether the intended object list appears in the final link for a given `.config`.
- Runtime signal is platform bring-up matching the enabled board symbols.
