# Research: sources/linux/arch/parisc/install.sh

## Purpose
Implements the PA-RISC `make install` helper that copies a built kernel image and `System.map` into the target install directory.

## Important APIs/Data Structures
The script-level interface is its four positional arguments plus the file operations driven by `echo`, `base`, `mv`, `cat`, `cp`.

## Control Flow
The script runs linearly: detect whether the installed image is compressed by filename, choose `vmlinuz` or `vmlinux`, rotate any existing installed image to `.old`, copy in the new kernel, then perform the same rotate-and-copy sequence for `System.map`.

## Dependencies
It depends on a POSIX shell environment and standard file utilities such as `echo`, `base`, `mv`, `cat`, `cp`. It also assumes the top-level kernel install target passes valid image, map, version, and destination arguments.

## Integration Points
It integrates with the top-level kernel `make install` target rather than with runtime kernel code. The script assumes the caller passes kernel version, image path, map path, and destination prefix in the standard architecture install contract.

## Risks
The script overwrites install targets in place and trusts its positional arguments. A wrong destination prefix or image path can silently install the wrong kernel or map file, and there is no validation beyond shell `set -e` failures.

## Test/Build Signals
The useful signal is a successful `make install` run that leaves updated kernel and `System.map` files, plus `.old` backups when previous installs existed. There are no automated checks inside the script itself.
