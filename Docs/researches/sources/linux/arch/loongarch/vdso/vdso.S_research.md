# Research: sources/linux/arch/loongarch/vdso/vdso.S

## Purpose
This assembly file embeds the built LoongArch `vdso.so` binary into a page-aligned kernel object and publishes start/end symbols for it.

## Important APIs/data structures
- Symbols `vdso_start` and `vdso_end`.
- `.incbin "arch/loongarch/vdso/vdso.so"`.

## Control flow
- At link/build time, the file emits page-aligned data, starts `vdso_start`, includes the raw `vdso.so` bytes, aligns again, and marks `vdso_end`.

## Dependencies
- The generated `arch/loongarch/vdso/vdso.so`.
- Page-alignment support from `asm/page.h`.

## Integration points
- Kernel vDSO mapping setup uses `vdso_start` and `vdso_end` to expose the image to user processes.

## Risks
- The file assumes the shared object was already built and compatible with the kernel/user ABI.
- Incorrect alignment would break mapping assumptions or offset computations.

## Test/build signals
- Build signal: successful inclusion of the generated `vdso.so` blob.
- Runtime signal: processes receive a working mapped vDSO image.
