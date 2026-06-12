# Research: sources/linux/drivers/scsi/aic7xxx/Makefile

## Purpose
This Makefile describes how the Linux kernel builds the AIC7xxx and AIC79xx SCSI drivers, including bus-specific object composition, optional register pretty-print objects, firmware-generated headers, shipped fallback files, and the `aicasm` helper build.

## Important APIs/Data Structures
- `obj-$(CONFIG_SCSI_AIC7XXX) += aic7xxx.o` and `obj-$(CONFIG_SCSI_AIC79XX) += aic79xx.o` create aggregate kbuild targets.
- `aic7xxx-y` includes core files (`aic7xxx_core.o`, `aic7xxx_93cx6.o`), OSM/proc files, and conditional EISA/PCI/pretty-print objects.
- `aic79xx-y` includes core, PCI, OSM/proc, PCI OSM, and optional pretty-print objects.
- `clean-files` lists generated sequence/register headers and register print C files for both driver families.
- Explicit dependencies force driver objects to wait for generated `*_seq.h` and `*_reg.h` headers.

## Control Flow
For normal builds without firmware regeneration, the Makefile uses shipped generated C files for register pretty printing when enabled. If `CONFIG_AIC7XXX_BUILD_FIRMWARE=y` or `CONFIG_AIC79XX_BUILD_FIRMWARE=y`, it builds `aicasm` and uses it to generate `*_seq.h`, `*_reg.h`, and optionally `*_reg_print.c` from `.seq` and `.reg` sources.

Conditional object composition follows Kconfig: EISA includes AIC7770 objects for AIC7xxx; PCI includes PCI frontend objects; pretty-print options include decoded register output support. `WARNINGS_BECOME_ERRORS` adds `-Werror` through `ccflags-y`.

## Dependencies
- Depends on kbuild aggregate-object semantics and generated-file dependency handling.
- Uses source files in the same directory and the `aicasm` subdirectory.
- Depends on `CONFIG_SCSI_AIC7XXX`, `CONFIG_SCSI_AIC79XX`, `CONFIG_EISA`, `CONFIG_PCI`, firmware-build options, and pretty-print options.
- Firmware generation depends on `$(obj)/aicasm/aicasm`, built by recursing into `$(src)/aicasm`.

## Integration Points
- Connected to `Kconfig.aic7xxx` and `Kconfig.aic79xx` options.
- Supplies generated headers included by AIC7xxx/AIC79xx core sources.
- Includes `aic7770.o` and `aic7770_osm.o` when EISA support is enabled, integrating the listed AIC7770 source files into the `aic7xxx` aggregate.

## Risks
- Generated headers are prerequisites for many objects; missing or stale generation rules can break parallel builds.
- Firmware regeneration adds a host-tool dependency and can behave differently from shipped generated artifacts.
- Conditional pretty-print generation differs between firmware-build and non-firmware-build modes.
- `WARNINGS_BECOME_ERRORS` can turn compiler-version-specific warnings into build failures.

## Test/Build Signals
- Build matrix should cover `SCSI_AIC7XXX`, `SCSI_AIC79XX`, EISA, PCI, pretty-print on/off, and firmware-build on/off.
- `make clean` should remove generated `aic7xxx_seq.h`, `aic7xxx_reg.h`, `aic7xxx_reg_print.c`, `aic79xx_seq.h`, `aic79xx_reg.h`, and `aic79xx_reg_print.c`.
- Firmware-build tests should verify that `aicasm` is built before generated headers are needed.
