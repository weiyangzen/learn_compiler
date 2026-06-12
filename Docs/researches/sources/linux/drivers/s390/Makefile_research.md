# Research: sources/linux/drivers/s390/Makefile

## Purpose
This Makefile is the top-level build dispatcher for S/390-specific Linux device drivers. It includes all major S/390 driver subdirectories in the built-in object traversal.

## Important APIs/Data Structures
- `obj-y` is the kernel build system variable used to always descend into listed directories for this architecture scope.
- The included directories are `cio/`, `block/`, `char/`, `crypto/`, `net/`, `scsi/`, and `virtio/`.

## Control Flow
There is no runtime control flow. During kbuild evaluation, this file appends S/390 driver subdirectories to `obj-y`; each subdirectory's own Makefile and Kconfig symbols then determine which objects are compiled built-in or as modules.

## Dependencies
The file depends on kbuild's recursive directory handling and on the presence of the listed subdirectories. It is relevant only when the S/390 driver tree is part of the architecture build.

## Integration Points
This is the build entry point that makes `drivers/s390/block/Makefile` reachable, which in turn builds DASD, DCSSBLK, and SCM block support depending on Kconfig.

## Risks
Because all directories are listed in `obj-y`, accidental removal or renaming of a subdirectory breaks the S/390 driver build traversal. Feature selection is intentionally delegated; this file does not enforce Kconfig guards itself.

## Test/Build Signals
The primary signal is successful kbuild descent into all listed directories during an S/390 kernel build. Changes here would be validated by an architecture build or by checking that expected subdirectory object lists are evaluated.
