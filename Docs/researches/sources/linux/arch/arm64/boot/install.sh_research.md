# Research: sources/linux/arch/arm64/boot/install.sh

## Purpose
This shell script implements `make install` for the arm64 kernel image. Its job is to copy the built kernel image and `System.map` into the chosen install directory while preserving the previous versions as `.old`.

## Important APIs/data structures
The script consumes four positional arguments: kernel version, kernel image path, System.map path, and install directory. Its key variables are `base`, which becomes either `vmlinuz` or `vmlinux`, and the destination filenames formed as `$4/$base-$1` and `$4/System.map-$1`.

## Control flow
It exits on error via `set -e`, classifies the image as compressed if the basename is `Image.gz` or `vmlinuz.efi`, rotates any existing target files to `.old`, writes the kernel image with `cat`, and finally copies the System.map with the same backup pattern.

## Dependencies
It depends on standard POSIX shell tools such as `basename`, `mv`, `cat`, and `cp`, and on its caller passing valid positional arguments.

## Integration points
The script integrates with the kernel build system's `make install` target and with downstream bootloader or packaging workflows that expect versioned kernel and System.map files.

## Risks
Arguments are not shell-quoted, so paths containing spaces or glob characters would behave poorly. The script also assumes the install directory exists and that simple file replacement semantics are acceptable for the target environment.

## Test/build signals
The direct signal is a successful `make install` run producing `$base-$version` and `System.map-$version`, with previous files moved to `.old` when present.
