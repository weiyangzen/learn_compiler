# Research: sources/linux/drivers/scsi/pm8001/Makefile

## Purpose
This Makefile defines the build composition for the PM8001/PM80xx SAS/SATA 6G HBA driver.

## Important APIs/Data Structures
- `obj-$(CONFIG_SCSI_PM8001) += pm80xx.o` builds the driver when the PM8001 SCSI config symbol is selected.
- `pm80xx-y` lists component objects: initialization, SAS transport logic, control paths, hardware-interface implementations, and tracepoints.
- `CFLAGS_pm80xx_tracepoints.o := -I$(src)` adds the local source directory include path for tracepoint compilation.

## Control Flow
There is no runtime control flow. Kbuild expands the selected symbol into the composite `pm80xx.o` object and links the listed implementation objects in order.

## Dependencies
The file depends on the kernel kbuild system and the `CONFIG_SCSI_PM8001` symbol. It assumes sibling sources such as `pm8001_init.c`, `pm8001_sas.c`, `pm8001_ctl.c`, `pm8001_hwi.c`, `pm80xx_hwi.c`, and `pm80xx_tracepoints.c` exist.

## Integration Points
This Makefile is the build entry for the PM8001 driver family. It connects the small `pm8001_chips.h` inline register helpers to the larger implementation objects that include them.

## Risks
- Tracepoint compilation depends on local include visibility; removing `-I$(src)` can break generated tracepoint header includes.
- The composite object name `pm80xx.o` differs from the directory and config symbol naming, so packaging and module-name expectations should be checked when changing it.

## Test/Build Signals
Successful build with `CONFIG_SCSI_PM8001=m` or `y` should compile all listed objects and produce/link `pm80xx`. Missing implementation files or tracepoint include failures are the likely build break signals.
