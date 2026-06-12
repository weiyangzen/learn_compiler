# Research: sources/linux/arch/x86/boot/genimage.sh

## Purpose
Generates several x86 bootable image formats from a built `bzImage`, optional initrds, and helper tools. It supports floppy, hard-disk, and ISO layouts and can optionally prepare EFI shell boot paths when the kernel image is an EFI application.

## Important APIs/Data Structures
- Utility functions `verify`, `le`, `efiarch`, `findsyslinux`, `findovmf`, and `filesizes` validate inputs and discover helper binaries.
- `do_mcopy` populates the target filesystem with the kernel, initrds, syslinux config, optional startup script, and optional EFI shell.
- Format-specific generators `genbzdisk`, `genfdimage144`, `genfdimage288`, `genhdimage`, and `geniso` build the requested output image.

## Control Flow
The script parses its arguments, verifies the kernel image, gathers readable initrd inputs, and derives EFI architecture metadata if the kernel is PE/EFI bootable. It then branches on `diskfmt`: floppy variants use `mformat` plus `syslinux`, hard-disk images calculate enough capacity for files and metadata, write an MBR, partition and format the image, and install syslinux, while ISO output stages files in a temporary directory and runs `genisoimage` followed by `isohybrid` when available.

## Dependencies
Requires bash, syslinux/isolinux, mtools, genisoimage, and optionally OVMF/EDK2 EFI shells depending on the chosen image type. It also relies on external Unix tools such as `find`, `dd`, `od`, `awk`, and `basename`.

## Integration Points
Used from the x86 boot build as the image-generation backend behind targets like `fdimage*`, `hdimage`, and `isoimage`. It turns the built kernel plus initrds into artifacts suitable for BIOS or EFI boot experiments.

## Risks
The script shells out to many host tools and filesystems helpers, so portability and environment drift are the main failure modes. EFI support is best-effort and depends on finding compatible helper binaries and shell images on the host.

## Test/Build Signals
Build/test signal is concrete artifact creation: the requested image file should exist and contain the expected syslinux or ISO structures. Runtime validation comes from actually booting those generated images under BIOS or EFI firmware.
