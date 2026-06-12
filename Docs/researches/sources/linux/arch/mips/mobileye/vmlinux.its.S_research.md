# Research: sources/linux/arch/mips/mobileye/vmlinux.its.S

## Purpose
Defines the base FIT-image source used to package a Mobileye MIPS kernel image.

## Important APIs/data structures
- Root properties include `description = KERNEL_NAME` and `#address-cells = <ADDR_CELLS>`.
- The `kernel` image node embeds `VMLINUX_BINARY`, tags it as a MIPS Linux kernel, sets compression, and supplies `load` and `entry` addresses from preprocessor macros.
- A default configuration `conf-default` points to the `kernel` image node.

## Control flow
During preprocessing/build, macros expand into the kernel name, binary path, load/entry addresses, and compression mode. The resulting DTS-formatted FIT source becomes the base container that optional board fragments can extend with FDT images and board-specific configurations.

## Dependencies
Depends on preprocessor symbols such as `KERNEL_NAME`, `ADDR_CELLS`, `ADDR_BITS`, `VMLINUX_BINARY`, `VMLINUX_COMPRESSION`, `VMLINUX_LOAD_ADDRESS`, and `VMLINUX_ENTRY_ADDRESS`.

## Integration points
Serves as the common FIT template that board-specific fragments like `board-epm5.its.S` augment. It is part of the kernel image packaging flow rather than runtime kernel execution.

## Risks
Mis-set load or entry addresses would produce bootloader-visible failures. Because the file is macro-driven, many errors only appear after preprocessing or at boot.

## Test/build signals
The presence of FIT-specific DTS syntax and `incbin` of the built kernel binary are the main signals. Validation is through successful FIT generation and boot.
