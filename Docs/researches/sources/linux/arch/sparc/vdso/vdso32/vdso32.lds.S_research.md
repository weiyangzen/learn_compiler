# Research: sources/linux/arch/sparc/vdso/vdso32/vdso32.lds.S

## Purpose
Defines the compat 32-bit SPARC vDSO version script on top of the shared layout script.

## Important APIs/Data Structures
- Exports `clock_gettime`, `__vdso_clock_gettime`, `clock_gettime64`, `__vdso_clock_gettime64`, `gettimeofday`, and `__vdso_gettimeofday` under `LINUX_2.6`.
- Includes the common layout after defining `BUILD_VDSO32`.

## Control Flow
- The file inherits the common linker layout and then narrows the public ABI to the compat-facing symbol set.

## Dependencies
- Depends on the common layout and the compat wrappers compiled from `vdso32/vclock_gettime.c`.

## Integration Points
- Used by the vDSO build to create the 32-bit `linux-gate.so.1` image.

## Risks
- Symbol-export mistakes here would immediately change the compat userspace ABI surface.

## Test/Build Signals
- Build signal is a compat vDSO image that links and exports the expected clock and gettimeofday symbols.
