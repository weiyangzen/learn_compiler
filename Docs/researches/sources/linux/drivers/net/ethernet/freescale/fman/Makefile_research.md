# Research: sources/linux/drivers/net/ethernet/freescale/fman/Makefile

## Purpose

This Makefile describes how the Freescale/NXP DPAA FMan driver directory is built when `CONFIG_FSL_FMAN` is enabled. It sets an include path for local FMan headers and groups core, port, and MAC-specific objects into three composite kernel objects.

## Important APIs/data structures

- `subdir-ccflags-y += -I$(srctree)/drivers/net/ethernet/freescale/fman` adds the FMan directory to the compiler include search path for all objects in this directory.
- `obj-$(CONFIG_FSL_FMAN)` includes three composite objects: `fsl_dpaa_fman.o`, `fsl_dpaa_fman_port.o`, and `fsl_dpaa_mac.o`.
- `fsl_dpaa_fman-objs` is composed from `fman_muram.o`, `fman.o`, `fman_sp.o`, and `fman_keygen.o`.
- `fsl_dpaa_fman_port-objs` is composed from `fman_port.o`.
- `fsl_dpaa_mac-objs` is composed from `mac.o`, `fman_dtsec.o`, `fman_memac.o`, and `fman_tgec.o`.

## Control flow

There is no runtime control flow. Build flow is controlled by Kbuild:

- If `CONFIG_FSL_FMAN` is disabled, none of these objects are built from this Makefile.
- If it is enabled as built-in or module, Kbuild compiles the listed component objects and links them into the three composite FMan objects.

## Dependencies

- Depends on the Kconfig symbol `CONFIG_FSL_FMAN`.
- Depends on source files in the same FMan directory matching the listed object names.
- The added include path supports local header includes without long relative paths.

## Integration points

- Paired with `sources/linux/drivers/net/ethernet/freescale/fman/Kconfig`.
- Splits the FMan subsystem into core/MURAM/storage-parser/keygen support, port support, and MAC support for dTSEC, mEMAC, and tGEC variants.
- The composite object names are the linkage units consumed by the parent kernel networking build.

## Risks

- Adding local include flags directory-wide can mask include path issues if a local header has the same name as another header.
- Missing any listed source object will fail the build only when `CONFIG_FSL_FMAN` is enabled.
- Object grouping controls module/link boundaries; moving files between groups can change symbol visibility and module dependencies.

## Test/build signals

- Build signal: with `CONFIG_FSL_FMAN=y/m`, Kbuild should compile all listed component objects and link the three composite objects.
- Configuration signal: with `CONFIG_FSL_FMAN=n`, this directory contributes no objects.
- Link signal: unresolved symbols in any FMan component will surface at the composite object link stage.
