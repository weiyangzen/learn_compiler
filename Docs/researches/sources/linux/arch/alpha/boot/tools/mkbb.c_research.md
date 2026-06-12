# Research: sources/linux/arch/alpha/boot/tools/mkbb.c

## Purpose
`mkbb.c` is a host-side utility that installs an SRM-compatible boot block onto a target device by merging a 512-byte Alpha boot block image with the existing on-disk disklabel and recomputing the boot-block checksum.

## Important APIs/data structures
- Minimal local `struct disklabel`: enough of the BSD disklabel layout to preserve label fields without pulling in kernel headers.
- `union bootblock`: overlays the raw 512-byte sector with the disklabel region and checksum slot.
- `main(argc, argv)`: performs all argument parsing and I/O.
- `bootblock_label` and `bootblock_checksum` macros select the union fields used during merge/update.

## Control flow
`main()` validates that exactly a device path and `lxboot` image were supplied, opens the device read/write and the bootloader image read-only, reads 512 bytes from both, copies the device’s disklabel into the bootloader image, zeroes the checksum field, sums the first 63 quadwords into `bootblock_checksum`, seeks back to the device start, and writes the resulting 512-byte sector back out.

## Dependencies
- Host libc/POSIX interfaces: `open`, `read`, `write`, `lseek`, `close`, `perror`, `fprintf`, `exit`.
- Assumes `unsigned long` quadwords match the SRM boot-block checksum interpretation.

## Integration points
- Consumes the Alpha boot block image produced by the boot build process.
- Operates on real block devices that already contain a disklabel, preserving that label while installing loader metadata.
- Fits the SRM/miniloader installation workflow for Alpha systems.

## Risks
- It exits with status `0` even on many error paths, which can hide failures in automation.
- It assumes the input boot block is exactly 512 bytes and the host word size/layout matches the expected checksum format.
- Writing directly to the target device is destructive if the wrong path is supplied.

## Test/build signals
- The utility is a normal host build artifact rather than a target-kernel object.
- Success is indicated by exact 512-byte reads/writes and by boot firmware recognizing the installed sector afterward.
