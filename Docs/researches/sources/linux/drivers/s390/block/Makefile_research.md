# Research: sources/linux/drivers/s390/block/Makefile

## Purpose
This Makefile maps S/390 block-driver Kconfig symbols to compiled object groups. It defines composite modules for DASD core and DASD disciplines, plus DCSSBLK and SCM block support.

## Important APIs/Data Structures
- `dasd_mod-objs` groups `dasd.o`, ioctl, proc, devmap, gendisk, ERP, and optional EER code into the DASD core module.
- `dasd_eckd_mod-objs`, `dasd_fba_mod-objs`, and `dasd_diag_mod-objs` define discipline-specific module contents.
- `scm_block-objs` combines `scm_drv.o` and `scm_blk.o`.
- `obj-$(CONFIG_...)` entries select final objects based on Kconfig.

## Control Flow
There is no runtime control flow. During kbuild evaluation, object list variables are expanded according to selected symbols. If `CONFIG_DASD_EER` is set, `dasd_eer.o` is appended to the DASD core object group. The selected `obj-*` lines then produce built-in objects or loadable modules.

## Dependencies
The file depends on Kconfig symbols from the neighboring `Kconfig` and source files in the same directory. Its composite object names must match module names expected by runtime code, such as `DASD_DIAG_MOD` in `dasd.c`, which requests `"dasd_diag_mod"`.

## Integration Points
This is the build link between `CONFIG_DASD*` options and the core/disciplines used by CCW DASD drivers. It controls whether `dasd.c` is included in `dasd_mod.o` and whether the DIAG discipline can be autoloaded.

## Risks
Renaming composite module targets can break `request_module()` users. Conditional inclusion of `dasd_eer.o` must match source references guarded by `CONFIG_DASD_EER`. Since discipline modules depend on core exports from `dasd.o`, modular build combinations must preserve symbol visibility.

## Test/Build Signals
Signals include successful kbuild for `CONFIG_DASD=y/m`, discipline modules enabled independently, `CONFIG_DASD_EER` on/off builds, and module autoload of `dasd_diag_mod` when DIAG access is requested.
