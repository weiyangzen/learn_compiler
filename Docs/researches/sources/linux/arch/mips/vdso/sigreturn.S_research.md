# Research: sources/linux/arch/mips/vdso/sigreturn.S

## Purpose
Provides tiny vDSO signal-return trampolines that issue the appropriate MIPS signal-return syscalls for supported ABIs.

## Important APIs/Data Structures
- No single dominant API surface is declared locally; the file mainly contributes glue or metadata.

## Control Flow
- The file is primarily declarative, so runtime control flow is expressed indirectly through the symbols, macros, or build metadata it contributes.

## Dependencies
- Included headers: `asm/vdso/vdso.h`, `uapi/asm/unistd.h`, `asm/regdef.h`, `asm/asm.h`.

## Integration Points
- This file integrates by being compiled into the active architecture image and referenced by neighboring platform code.

## Risks
- Behavior is configuration-dependent, so uncommon ABI or SoC combinations can diverge from the best-tested path.
- vDSO code must preserve userspace ABI, ELF shape, and relocation-free constraints simultaneously, so even minor cleanups can break old toolchains or loaders.

## Test/Build Signals
- This file is validated indirectly by assembly success and by boot/runtime behavior on the target CPU; there is no standalone test scaffold in the file.
