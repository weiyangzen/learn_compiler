# Research: sources/linux/drivers/scsi/libsas/Makefile

## Purpose

`Makefile` defines how the libsas helper library is assembled from its component objects. It wires Kconfig symbols to object inclusion and adds a local include path/debug flag for compiling the SAS helper sources.

## Important APIs/Data Structures

- `obj-$(CONFIG_SCSI_SAS_LIBSAS) += libsas.o` builds the aggregate `libsas.o` object when the core libsas symbol is enabled.
- `libsas-y` lists mandatory component objects: `sas_init.o`, `sas_phy.o`, `sas_port.o`, `sas_event.o`, `sas_discover.o`, `sas_expander.o`, `sas_scsi_host.o`, and `sas_task.o`.
- `libsas-$(CONFIG_SCSI_SAS_ATA) += sas_ata.o` conditionally adds ATA support.
- `libsas-$(CONFIG_SCSI_SAS_HOST_SMP) += sas_host_smp.o` conditionally adds host SMP support.
- `ccflags-y := -DDEBUG -I$(srctree)/drivers/scsi` adds debug definition and the SCSI driver include path for all objects in this directory.

## Control Flow

The kernel build system expands the `libsas-y` object list into a single composite object. Kconfig values determine whether the optional ATA and host SMP files are appended. The resulting `libsas.o` is then built into the kernel or a module depending on `CONFIG_SCSI_SAS_LIBSAS`.

## Dependencies

The build depends on Kconfig symbols from the local `Kconfig`, the kernel kbuild composite-object mechanism, and headers under `drivers/scsi` made visible by the include flag. Optional objects depend on external libata/SATA and SMP transport APIs according to their Kconfig guards.

## Integration Points

- Local libsas C files are integrated into one composite object, so internal symbols can be shared across the library.
- `sas_ata.c` and `sas_host_smp.c` are only linked when their configuration symbols are enabled.
- Low-level SAS drivers consume the resulting libsas module/object through exported symbols and transport callbacks.

## Risks

- Adding a source file without listing it here will compile cleanly only if no references require it; otherwise link errors or missing functionality result.
- Optional object placement must stay consistent with Kconfig dependencies to avoid unresolved libata or SMP symbols.
- `-DDEBUG` can affect debug logging and conditional code in all local compilation units.

## Test/Build Signals

- Build matrix checks should verify core-only, ATA-enabled, host-SMP-enabled, and all-enabled configurations.
- Link success of the composite `libsas.o` confirms object list completeness for the selected feature set.
- Include-path failures will appear as missing local SCSI headers during compilation.
