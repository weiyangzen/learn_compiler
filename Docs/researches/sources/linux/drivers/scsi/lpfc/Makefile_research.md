# Research: sources/linux/drivers/scsi/lpfc/Makefile

## Purpose
Defines Kbuild rules for the Emulex/Broadcom `lpfc` Fibre Channel host bus adapter driver.

## Important APIs/Data Structures
Important Kbuild variables are `ccflags-$(GCOV)`, optional `ccflags-y += -Werror` under `WARNINGS_BECOME_ERRORS`, `obj-$(CONFIG_SCSI_LPFC) := lpfc.o`, and `lpfc-objs`. The composite driver object includes memory, SLI, CT, ELS, discovery, initialization, mailbox, SCSI, attribute, vport, debugfs, BSG, NVMe, NVMET, and VMID object files.

## Control Flow
During a kernel build, enabling `CONFIG_SCSI_LPFC` builds the composite `lpfc.o` from the listed object files. If GCOV is enabled, coverage instrumentation and `-O0` are added. If the external make variable `WARNINGS_BECOME_ERRORS` is set, warnings are promoted to errors for this directory.

## Dependencies
Depends on Kbuild, `CONFIG_SCSI_LPFC`, optional `GCOV`, and source files in the same `lpfc` directory. Functional dependencies such as SCSI, Fibre Channel transport, NVMe FC, debugfs, and BSG are resolved by the C sources and Kconfig outside this file.

## Integration Points
This Makefile is the build aggregation point for the `lpfc` driver. It ties the shared definitions in `lpfc.h` to implementation files such as `lpfc_init.c`, `lpfc_sli.c`, `lpfc_scsi.c`, `lpfc_nvme.c`, and `lpfc_nvmet.c` by linking them into one driver object.

## Risks
Missing an implementation object from `lpfc-objs` can produce unresolved symbols or silently omit a feature path. Adding strict `-Werror` through `WARNINGS_BECOME_ERRORS` can break builds on compiler-version-specific warnings. GCOV `-O0` changes optimization and can expose timing or size differences in debug builds.

## Test/Build Signals
Build signals include `CONFIG_SCSI_LPFC=m` and `CONFIG_SCSI_LPFC=y` successfully producing `lpfc.o` or `lpfc.ko`, no unresolved references among the listed objects, and optional GCOV and warning-as-error builds completing when those flags are requested.
