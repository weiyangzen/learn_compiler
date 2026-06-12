# Research: sources/linux/drivers/scsi/bnx2fc/Makefile

## Purpose
This Makefile wires the `bnx2fc` FCoE offload driver into the kernel build when `CONFIG_SCSI_BNX2X_FCOE` is enabled.

## Important APIs/Data Structures
The key build declarations are:

- `obj-$(CONFIG_SCSI_BNX2X_FCOE) += bnx2fc.o`
- `bnx2fc-y := bnx2fc_els.o bnx2fc_fcoe.o bnx2fc_hwi.o bnx2fc_io.o bnx2fc_tgt.o bnx2fc_debug.o`

These describe a composite object named `bnx2fc.o` made from six implementation objects.

## Control Flow
There is no runtime control flow. The kernel build system expands `obj-*` and `bnx2fc-y` to compile and link the constituent objects into a single built-in object or loadable module, depending on the Kconfig tristate value.

## Dependencies
The Makefile depends on the `SCSI_BNX2X_FCOE` Kconfig symbol. Source-level dependencies are resolved through includes in the listed `.c` files, especially `bnx2fc.h`, the HSI header, libfc/libfcoe headers, and CNIC headers.

## Integration Points
The linked module combines selected files from this work item with `bnx2fc_io.o` and `bnx2fc_tgt.o`, which are outside this research subset. `bnx2fc_fcoe.o` provides module entry points and transport/CNIC registration; `bnx2fc_hwi.o` provides firmware and fast-path hardware operations; `bnx2fc_els.o` provides ELS support; `bnx2fc_debug.o` provides shared debug helpers.

## Risks
Object ordering can matter for init sections and symbol resolution during composite linking. Omitting any listed object would break cross-file prototypes declared in `bnx2fc.h`. Adding files without Kconfig dependency updates could introduce unresolved external dependencies.

## Test/Build Signals
The primary signal is a successful kernel build for `CONFIG_SCSI_BNX2X_FCOE=m` or `=y`, producing `bnx2fc.ko` in module builds. Link failures would expose missing definitions across the composite object.
