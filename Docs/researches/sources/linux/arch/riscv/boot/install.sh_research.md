# Research: sources/linux/arch/riscv/boot/install.sh

## Purpose
This shell script implements `make install` for RISC-V kernel images by copying the built kernel artifact and `System.map` into the chosen install path with versioned names.

## Important APIs/data structures
It consumes four positional arguments: kernel version, kernel image path, System.map path, and the default install path. It decides whether to install as `vmlinuz-$version` or `vmlinux-$version` based on the image filename pattern.

## Control flow
The script exits on error (`set -e`), classifies the input image as compressed or normal, rotates any existing target files to `.old`, writes the kernel image with `cat`, then copies `System.map` similarly with old-file rotation.

## Dependencies
It depends on POSIX shell behavior, `mv`, `cat`, `cp`, and the calling Makefile passing the four expected arguments.

## Integration points
`arch/riscv/Makefile` uses the generic install command path, which eventually invokes this script for RISC-V images.

## Risks
The script assumes the destination directory exists and performs overwrite-style installation. It also relies on filename conventions to decide between `vmlinuz` and `vmlinux`, so nonstandard image names could install under the wrong base name.

## Test/build signals
Signals include successful `make install`, correct file naming for compressed versus uncompressed images, and preservation of previous installs as `.old`.
