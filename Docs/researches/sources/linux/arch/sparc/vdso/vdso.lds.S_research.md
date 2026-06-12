# Research: sources/linux/arch/sparc/vdso/vdso.lds.S

## Purpose
Wraps the common layout script with the 64-bit SPARC vDSO version script and exported symbol set.

## Important APIs/Data Structures
- Exports `clock_gettime`, `__vdso_clock_gettime`, `gettimeofday`, and `__vdso_gettimeofday` under `LINUX_2.6`.
- Includes `vdso-layout.lds.S` after defining `BUILD_VDSO64`.

## Control Flow
- The linker first inherits the common section layout, then applies the version script so only the intended public symbols remain globally visible.

## Dependencies
- Depends on the common layout script and the symbol names implemented in `vclock_gettime.c`.

## Integration Points
- Used by the vDSO makefile to produce the 64-bit `linux-vdso.so.1` image.

## Risks
- An incorrect export list would either hide required ABI symbols or leak internal ones into the userspace contract.

## Test/Build Signals
- Build signal is a linked 64-bit vDSO with exactly the expected exported versioned symbols.
