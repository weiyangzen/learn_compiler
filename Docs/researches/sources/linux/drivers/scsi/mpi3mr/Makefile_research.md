# Research: sources/linux/drivers/scsi/mpi3mr/Makefile

## Purpose
This Makefile defines how the Broadcom MPI3MR SCSI driver is assembled by Kbuild. It maps the `CONFIG_SCSI_MPI3MR` Kconfig symbol to the final `mpi3mr.o` driver object and lists the component objects that make up that driver.

## Important APIs/data structures
`obj-$(CONFIG_SCSI_MPI3MR) += mpi3mr.o` is the Kbuild entry controlling inclusion of the driver. `mpi3mr-y` lists the constituent object files: `mpi3mr_os.o`, `mpi3mr_fw.o`, `mpi3mr_app.o`, and `mpi3mr_transport.o`.

## Control flow
There is no runtime control flow. During the kernel build, Kbuild evaluates `CONFIG_SCSI_MPI3MR`; if it is `y`, `mpi3mr.o` is linked into the built-in driver set, and if it is `m`, it is linked as a loadable module. The `mpi3mr-y` list controls which implementation objects are linked into that aggregate object.

## Dependencies
The Makefile depends on the `SCSI_MPI3MR` symbol being defined by the matching Kconfig file. It also depends on the listed C implementation files existing in the same directory and compiling successfully with the MPI protocol headers under `mpi/`.

## Integration points
This file is the build integration point between SCSI Kconfig selection and the MPI3MR implementation files. The object split suggests `mpi3mr_os.o` carries Linux OS/SCSI glue, `mpi3mr_fw.o` carries firmware/MPI interaction, `mpi3mr_app.o` carries application or management interfaces, and `mpi3mr_transport.o` carries transport-class integration.

## Risks
The aggregate object name and `mpi3mr-y` list must stay aligned with source files and module metadata. Removing an object from the list can silently drop a subsystem from the driver link; adding a source file without adding it here leaves it unbuilt. The Makefile does not express conditional subfeatures, so any per-feature dependencies must be handled in code or Kconfig.

## Test/build signals
Build validation is a kernel or module build with `CONFIG_SCSI_MPI3MR=y` and `CONFIG_SCSI_MPI3MR=m`, confirming that `mpi3mr.o` or `mpi3mr.ko` links with all four component objects. Link failures for missing symbols across OS, firmware, app, and transport objects are the primary signal that this Makefile and the implementation split are out of sync.
