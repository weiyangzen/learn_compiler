# Research: sources/linux/arch/arm/boot/install.sh

## Purpose
This shell script implements `make install` behavior for ARM kernels. It copies either a compressed `zImage` or an uncompressed kernel image plus the corresponding `System.map` into the target install directory, preserving the previous versions as `.old`.

## Important APIs/Data Structures
The script’s API is positional arguments: `$1` kernel version, `$2` kernel image path, `$3` System.map path, and `$4` install directory. It uses simple shell variables such as `base` to distinguish `vmlinuz` from `vmlinux`.

## Control Flow
It first checks whether the input image basename is `zImage` to choose compressed versus normal install naming. It rotates any existing destination image and `System.map` to `.old`, copies the new files into place, and finally tries to run `/sbin/loadmap`, otherwise printing a manual-install notice.

## Dependencies
It depends on standard POSIX shell utilities like `basename`, `mv`, `cat`, and `cp`, and assumes `$4` is writable. The optional `/sbin/loadmap` integration is an external environment dependency.

## Integration Points
This script is invoked by the kernel build/install flow for ARM architectures. It integrates with downstream bootloader or distro conventions through the file naming pattern `vmlinuz-$version` or `vmlinux-$version`.

## Risks
The script has minimal quoting and validation, so paths containing spaces or unexpected shell characters are a practical risk. It also assumes direct file-copy installation is the desired policy, which may not match modern boot partition or package-managed deployments.

## Test/Build Signals
The relevant signal is a successful `make install` run placing the expected kernel and `System.map` files. Real validation comes from confirming the installed image boots and that any loader integration using the copied filenames still works.
