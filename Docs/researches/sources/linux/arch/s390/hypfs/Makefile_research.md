# Research: sources/linux/arch/s390/hypfs/Makefile

## Purpose
This Makefile controls which hypervisor filesystem support objects are built for s390. It separates the base debugfs or hypervisor-data producers from the optional full filesystem pieces behind CONFIG_S390_HYPFS_FS.

## Important APIs/Data Structures
The important build interfaces are the obj-$(CONFIG_S390_HYPFS) assignments for hypfs_dbfs.o, hypfs_diag.o, hypfs_diag0c.o, hypfs_sprp.o, hypfs_vm.o and the obj-$(CONFIG_S390_HYPFS_FS) assignments for hypfs_diag_fs.o, hypfs_vm_fs.o, and inode.o. There is no runtime API here, only object selection.

## Control Flow
Configuration symbols expand these assignments during the build. Enabling CONFIG_S390_HYPFS pulls in the base data-collection and debugfs-facing code, while CONFIG_S390_HYPFS_FS additionally enables the real filesystem-facing support objects.

## Dependencies
It depends on the matching Kconfig symbols elsewhere in the tree and on the listed object files continuing to provide coherent init or exit behavior when selected together. Several referenced sources are outside the current subset, so this file also points to integration boundaries beyond the inspected files.

## Integration Points
Within the listed subset, hypfs_dbfs.c, hypfs_diag.c, and the header files participate through these rules. The Makefile is therefore the build-time link between the hypfs control plane and the implementation pieces reviewed here.

## Risks
The main risk is selection drift across the broader hypfs directory, especially because some objects in the build rules are outside the current subset. Reviewers focusing only on the listed files can miss that runtime behavior may also depend on those sibling objects.

## Test/Build Signals
The build output is the signal: enabling CONFIG_S390_HYPFS or CONFIG_S390_HYPFS_FS should produce the expected object set. Link or init failures usually reflect mismatches surfaced by these selection rules.
