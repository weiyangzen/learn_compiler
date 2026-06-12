# Research: sources/linux/arch/mips/vdso/genvdso.c

## Purpose
Implements the host-side generator that patches a built vDSO ELF, validates its structure, extracts required symbol offsets, and emits the C image metadata consumed by the kernel build.

## Important APIs/Data Structures
- function `swap_uint##bits()` calling `bits`
- function `*map_vdso()` calling `open, fprintf, strerror`
- function `patch_vdso()` calling `patch_vdso64, patch_vdso32`
- function `get_symbols()` calling `get_symbols64, get_symbols32`
- function `main()` calling `fprintf, map_vdso, patch_vdso`
- macro `BUILD_SWAP`
- macro `_FUNC`
- macro `FUNC`
- macro `_ELF`

## Control Flow
- Top-level execution visible in this file follows the function order: `swap_uint##bits()` -> `bits`; `*map_vdso()` -> `open, fprintf, strerror, fstat`; `patch_vdso()` -> `patch_vdso64, patch_vdso32`; `get_symbols()` -> `get_symbols64, get_symbols32`; `main()` -> `fprintf, map_vdso, patch_vdso, msync`.

## Dependencies
- Included headers: `sys/mman.h`, `sys/stat.h`, `sys/types.h`, `byteswap.h`, `elf.h`, `errno.h`, `fcntl.h`, `inttypes.h`, `stdarg.h`, `stdbool.h`.

## Integration Points
- This file integrates by being compiled into the active architecture image and referenced by neighboring platform code.

## Risks
- Behavior is configuration-dependent, so uncommon ABI or SoC combinations can diverge from the best-tested path.
- vDSO code must preserve userspace ABI, ELF shape, and relocation-free constraints simultaneously, so even minor cleanups can break old toolchains or loaders.

## Test/Build Signals
- For host tools, successful compilation and correct processing of representative ELF inputs are the relevant build signals.
