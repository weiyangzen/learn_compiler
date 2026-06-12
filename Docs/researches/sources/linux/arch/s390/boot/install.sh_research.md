# Research: sources/linux/arch/s390/boot/install.sh

## Purpose
This script is the architecture-specific fallback implementation of make install for s390. It does not configure a boot loader; it only copies the kernel image and System.map into the target path while preserving the previous versions as .old backups.

## Important APIs/Data Structures
The implicit interface is its four positional arguments: kernel version, kernel image path, System.map path, and default install directory. The only visible outputs are vmlinuz-<version>, System.map-<version>, and any rotated .old siblings in the target directory.

## Control Flow
The script exits on error, warns that INSTALLKERNEL is unavailable, renames existing target files to .old if present, writes the new kernel image by streaming the input file to the destination, and copies the System.map file.

## Dependencies
It depends on a POSIX shell plus mv, cat, and cp. It also depends on the caller supplying a writable target directory and sensible file paths in the conventional kernel install interface.

## Integration Points
The main integration point is the kernel build system invoking this script during make install on s390 when no richer installer is configured. Downstream bootloader configuration is intentionally left to external tooling or manual steps.

## Risks
The script is intentionally minimal: it offers no atomic install semantics, no bootloader update, and no verification beyond shell exit status. Using cat to write the kernel image also assumes local filesystem semantics are sufficient for the deployment environment.

## Test/Build Signals
Build-time validation is simply successful script invocation from the kernel install target. Operational success is the presence of the expected files in the install directory and the warning message reminding operators that extra bootloader work may still be required.
