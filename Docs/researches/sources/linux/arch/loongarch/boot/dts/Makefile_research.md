# Research: sources/linux/arch/loongarch/boot/dts/Makefile

## Purpose
This file enumerates the LoongArch device tree blobs to build. It is a small build-manifest layer for the architecture’s DT sources.

## Important APIs/Data Structures
Its key interface is the DTB object list assigned through Kbuild/DT make variables. There are no runtime data structures or functions here.

## Control Flow
There is no runtime flow. Build-time expansion tells the device tree build system which `.dtb` outputs belong to the LoongArch boot artifacts.

## Dependencies
It depends on the generic device tree build rules and on the presence of the referenced DTS files elsewhere in the boot subtree. The parent boot Makefile consumes the resulting DTBs.

## Integration Points
This file integrates with `boot/Makefile` and the architecture install path by deciding which DTB artifacts are available to package or deploy with the kernel image.

## Risks
Missing or stale DTB entries here can make an otherwise correct kernel unusable on specific boards because the required hardware description is not built. Since the file is short, omissions can be easy to overlook.

## Test/Build Signals
The direct signal is whether the expected LoongArch DTBs are produced during `dtbs` builds. Board boot tests using those DTBs are the practical validation.
