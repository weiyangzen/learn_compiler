# Research: sources/linux/arch/s390/Makefile

## Purpose
This is the main s390 architecture Makefile. It defines architecture-wide compiler, assembler, linker, decompressor, and build-target behavior for the s390 kernel.

## Important APIs/Data Structures
Key variables include `LD_BFD`, `KBUILD_LDFLAGS`, `KBUILD_AFLAGS_DECOMPRESSOR`, `KBUILD_CFLAGS_DECOMPRESSOR`, `STACK_SIZE`, `CC_FLAGS_MARCH`, `CC_FLAGS_EXPOLINE`, `KBUILD_IMAGE`, and the architecture build targets `bzImage`, `zfcpdump`, `archprepare`, and `vdso_prepare`.

## Control Flow
The file sets ELF format and PIC defaults, defines decompressor-safe flags, exports architecture and tuning flags derived from Kconfig (`MARCH_*`, `TUNE_*`), optionally enables expoline or stack protector support, and extends regular compile flags with s390-specific ABI requirements like `-mpacked-stack`, `-mbackchain`, and `-msoft-float`. It defines the high-level build graph: `all` builds `bzImage`, `bzImage` delegates into `arch/s390/boot`, `archprepare` builds tools and generated headers, and `prepare` includes a special `vdso_prepare` hack to resolve dependency ordering around `vdso-offsets.h`.

## Dependencies
It depends heavily on Kconfig symbols, compiler capability probes, the s390 boot/tools/kernel subtrees, and top-level Kbuild infrastructure.

## Integration Points
This file is the architectural build hub for the listed s390 boot Makefile, tools, and postlink flow. It passes build-state into the decompressor/boot code, selects expoline behavior consumed throughout the architecture, and drives the boot image generation pipeline.

## Risks
Because it sets ABI and code-generation rules globally, bad flag choices can make the kernel unbootable, incompatible with older machines, or inconsistent with the decompressor environment. The VDSO preparation hack is also fragile by nature because it works around circular-generation dependencies.

## Test/Build Signals
Successful `bzImage`, `zfcpdump`, and `archprepare` targets are direct signals. Compiler-probe-driven flag selection, generated VDSO offsets, and correct machine-level code generation for the selected `MARCH`/`TUNE` targets are the practical outputs.
