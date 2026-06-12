# Research: sources/linux/arch/powerpc/kernel/vdso/Makefile

## Purpose
This Makefile defines how the PowerPC vDSO shared objects, helper objects, linker scripts, and generated offset headers are built for both 32-bit and 64-bit variants.

## Important APIs/Data Structures
- `obj-vdso32` and `obj-vdso64` enumerate the assembly objects linked into each image.
- `targets`, `VDSOCC`, `CC32FLAGS`, `LD32FLAGS`, `LD64FLAGS`, `AS32FLAGS`, and `AS64FLAGS` control compilation and linking modes.
- Build rules generate `vdso32.so.dbg`, `vdso64.so.dbg`, `include/generated/vdso32-offsets.h`, and `include/generated/vdso64-offsets.h`.
- Special C object handling exists for `vgettimeofday.c` and `vgetrandom.c`.

## Control Flow
The file first imports generic vDSO checking logic, declares the per-ABI object lists, and applies ABI-specific compiler/linker flags. It then defines pattern rules for compiling `.S` and `.c` into 32-bit or 64-bit objects, links the final debug shared objects with the corresponding linker script first in the link line, and finally runs `nm` plus the helper scripts to generate offset headers used by the kernel.

## Dependencies
- Includes `lib/vdso/Makefile.include` for generic checking support.
- Depends on the linker scripts, assembly sources, wrapper objects, and the helper scripts `gen_vdso32_offsets.sh`/`gen_vdso64_offsets.sh`.
- Uses Kbuild variables such as `KBUILD_CFLAGS`, `CC_FLAGS_FTRACE`, `CLANG_FLAGS`, and cross-compile settings.

## Integration Points
- Produces the binaries later embedded by `vdso32_wrapper.S` and `vdso64_wrapper.S`.
- Drives generation of `include/generated/vdso*-offsets.h`, which other kernel code can consume for symbol offsets.
- Encodes toolchain workarounds, including the Go/r30 constraint and various 32-bit clang flag removals.

## Risks
- The vDSO ABI depends on exact flags, symbol exports, and linker-script ordering; seemingly minor toolchain flag changes can break runtime consumers.
- The generated-offset step is fragile enough that the Makefile explicitly avoids inlining it into other make functions.
- Mixed 32/64-bit builds and cross-toolchains are a recurring source of subtle failures here.

## Test/Build Signals
- Strong build-time signals: explicit `vdso*_ld_and_check` commands, generated header targets, and compiler flag filtering.
- Successful builds produce both `.so.dbg` images and generated offset headers; runtime verification happens through the kernel’s vDSO fast paths.
