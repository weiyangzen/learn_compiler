# Research: sources/linux/arch/s390/boot/Makefile

## Purpose
This Makefile builds the s390 boot image, including the decompressor-side object set, embedded symbol/info blobs, relocation data, and compressed kernel payload.

## Important APIs/Data Structures
Important build products are `bzImage`, `vmlinux`, `vmlinux.syms`, `syms.bin`, `syms.o`, `info.bin`, `info.o`, `vmlinux.bin`, `piggy.o`, and the generated `relocs.S`. Key object groups are `obj-y`, `obj-all`, `OBJECTS`, and `OBJECTS_ALL`.

## Control Flow
The file first disables tooling/instrumentation that is invalid in early boot code. It then reuses the decompressor flag set from the main s390 Makefile but forces a minimum architecture level of z10 so boot code can print an error on unsupported hardware. It links a boot-specific `vmlinux`, verifies that the `.boot.data` and `.boot.preserved.data` sections match the main kernel via hashed section comparisons, strips and compresses `vmlinux.bin`, converts symbol and info sections into embedded objects, waits for `relocs.S` from the postlink step, and finally `objcopy`s the boot `vmlinux` into `bzImage`.

## Dependencies
The file depends on the main s390 Makefile’s decompressor flags, the relocation postlink step, compression helpers, `objcopy`, `nm`, and the boot sources including `als.o` and `alternative.o`.

## Integration Points
This is the central build script for the listed s390 boot sources. It consumes `relocs.S` from `Makefile.postlink`, composes the early-boot runtime, and packages the final bootable image.

## Risks
Early-boot code is especially sensitive to instrumentation and architecture-level assumptions, which is why many sanitizers and coverage tools are disabled here. The section-compare rules are a notable safety mechanism: if preserved boot sections drift from the main kernel unexpectedly, the build fails.

## Test/Build Signals
The strongest signals are successful `section_cmp.*` validations, generated `relocs.S`, and production of `bzImage`. Failures in the section hash comparison are explicit build-time integrity checks.
