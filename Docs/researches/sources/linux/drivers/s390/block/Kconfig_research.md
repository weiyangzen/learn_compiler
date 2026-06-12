# Research: sources/linux/drivers/s390/block/Kconfig

## Purpose
This Kconfig file declares configuration options for S/390 block device drivers, including DASD core support, DASD discipline modules, profiling, extended error reporting, DCSS block devices, and Storage Class Memory block support.

## Important APIs/Data Structures
- `config DASD` enables direct access to S/390 DASD devices through the channel subsystem and depends on `CCW && BLOCK`.
- `config DASD_PROFILE` and `config DASD_EER` are boolean features layered on `DASD`.
- `config DASD_ECKD`, `DASD_FBA`, and `DASD_DIAG` select DASD access disciplines.
- `config DCSSBLK` depends on `S390 && BLOCK && ZONE_DEVICE` and selects `FS_DAX`.
- `config SCM_BLOCK` depends on `S390 && BLOCK && EADM_SCH && SCM_BUS`.

## Control Flow
There is no runtime flow. Kconfig evaluates dependencies, default tristate/boolean values, prompts, and help text. The selected values feed `drivers/s390/block/Makefile`, controlling which objects are compiled.

## Dependencies
The symbols depend on core S/390 infrastructure (`S390`, `CCW`, `EADM_SCH`, `SCM_BUS`), generic block support, zone-device support for DCSSBLK, and DASD for discipline/profile/EER options.

## Integration Points
These symbols directly map to Makefile entries such as `obj-$(CONFIG_DASD) += dasd_mod.o`, `obj-$(CONFIG_DASD_ECKD) += dasd_eckd_mod.o`, and `obj-$(CONFIG_SCM_BLOCK) += scm_block.o`. The DASD core file `dasd.c` includes conditional profiling code controlled by `CONFIG_DASD_PROFILE`.

## Risks
Defaults are permissive for DASD and common disciplines (`def_tristate y`), so unsupported or unwanted drivers may be included unless dependencies or user configuration exclude them. `DASD_DIAG` help recommends "N" unless running under VM, but it still defaults to enabled when DASD is available. Feature split must stay synchronized with Makefile object names and source-level `#ifdef`s.

## Test/Build Signals
Configuration tests include menu visibility under `S390 && BLOCK`, correct dependency pruning when `CCW` or `BLOCK` is absent, and expected object selection in the block Makefile. Build signals include successful compilation for built-in and modular combinations of DASD core and disciplines.
