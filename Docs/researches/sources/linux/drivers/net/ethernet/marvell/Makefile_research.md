# Research: sources/linux/drivers/net/ethernet/marvell/Makefile

## Purpose
This Makefile maps Marvell Ethernet Kconfig symbols to driver objects and subdirectories. It is the build dispatch point for the Marvell vendor tree.

## Important APIs/Data Structures
- Object rules build `mvmdio.o`, `mv643xx_eth.o`, `mvneta_bm.o`, `mvneta.o`, `pxa168_eth.o`, `skge.o`, and `sky2.o` from their matching config symbols.
- `obj-$(CONFIG_MVPP2) += mvpp2/` descends into the MVPP2 subdirectory when enabled.
- `obj-y` always descends into `octeon_ep/`, `octeon_ep_vf/`, `octeontx2/`, and `prestera/`; those subdirectories apply their own Kconfig-controlled object rules.

## Control Flow
Kbuild expands each `obj-$(CONFIG_...)` entry according to whether the related symbol is built in, modular, or disabled. Directory entries cause recursive descent. The unconditional `obj-y` subdirectory entries are always visited when the Marvell directory itself is entered, but driver objects inside those directories remain controlled by their local Makefiles and Kconfig symbols.

## Dependencies
- Consumes symbols defined in `sources/linux/drivers/net/ethernet/marvell/Kconfig` and nested Kconfig files.
- Depends on the parent Ethernet Makefile entering `marvell/` under the Marvell vendor gate.
- Depends on source files and subdirectory Makefiles matching the object and directory names listed here.

## Integration Points
- Connects `CONFIG_MVMDIO`, `CONFIG_MV643XX_ETH`, `CONFIG_MVNETA_BM`, `CONFIG_MVNETA`, `CONFIG_MVPP2`, `CONFIG_PXA168_ETH`, `CONFIG_SKGE`, and `CONFIG_SKY2` to actual builds.
- Provides recursive build integration for newer Marvell families under MVPP2, Octeon, OcteonTX2, and Prestera directories.
- Mirrors the menu structure in the Marvell Kconfig file.

## Risks
- Unconditional subdirectory descent increases reliance on nested Makefiles to avoid building disabled drivers.
- A mismatch between Kconfig symbols and object names will produce missing-driver or missing-object build failures.
- Adding a Marvell driver requires coordinated updates to Kconfig and this Makefile, or the symbol will not produce code.

## Test/Build Signals
- Enabling each listed config symbol should produce the corresponding object or directory descent in Kbuild output.
- Disabling a symbol should omit its object while still allowing unconditional nested directories to evaluate cleanly.
- Module builds should produce module artifacts for tristate symbols selected as `m`.
