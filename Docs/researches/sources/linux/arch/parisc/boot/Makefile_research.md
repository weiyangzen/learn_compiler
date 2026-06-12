# Research: sources/linux/arch/parisc/boot/Makefile

## Purpose
Boot-image staging makefile for PARISC. It transforms the linked kernel or compressed loader image into raw `image` and `bzImage` outputs with `objcopy`.

## Important APIs/Data Structures
Key build variables: `targets`, `targets`, `subdir-`. Key targets/rules: `targets`, `subdir-`, `$(obj)/image`, `$(obj)/bzImage`, `$(obj)/compressed/vmlinux`. Config guards visible in the file: `CONFIG_KERNEL_UNCOMPRESSED`.

## Control Flow
The main flow is target-based: `image` depends on `vmlinux`; `bzImage` depends on either uncompressed `vmlinux` or `compressed/vmlinux` according to `CONFIG_KERNEL_UNCOMPRESSED`; the compressed subdirectory is always declared for kbuild traversal.

## Dependencies
Behavior/layout depends on config guards such as `CONFIG_KERNEL_UNCOMPRESSED`. Build-time dependencies come through kbuild variables and inherited toolchain settings, including `targets`, `targets`, `subdir-`.

## Integration Points
Hooks into the arch makefile targets and delegates compressed-image creation to `arch/parisc/boot/compressed`.

## Risks
If the upstream kernel image format changes, the plain `objcopy` conversion can silently produce unusable firmware payloads. The config switch between compressed and uncompressed images is another easy integration mismatch.

## Test/Build Signals
Useful signals are `make arch/parisc/boot/image`, `make bzImage`, and verifying that `objcopy` emits non-empty outputs with the expected dependency path.
