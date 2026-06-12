# Research: sources/linux/arch/sparc/vdso/vclock_gettime.c

## Purpose
Exposes SPARC vDSO user entry points for `gettimeofday` and `clock_gettime` by wrapping the generic in-tree vDSO timekeeping implementation.

## Important APIs/Data Structures
- Entry points: `__vdso_gettimeofday()`, `__vdso_clock_gettime()`, and on 32-bit builds also `__vdso_clock_gettime64()`.
- Uses weak aliases so userland can call both the public names and the `__vdso_*` forms.

## Control Flow
- The file includes the generic `lib/vdso/gettimeofday.c` implementation and forwards each SPARC-facing wrapper to the right `__cvdso_*` helper based on build mode.
- Preprocessor branching chooses the 64-bit or 32-bit time structure ABI.

## Dependencies
- Depends on the generic vDSO gettime core and SPARC vDSO time data definitions.

## Integration Points
- Compiled into the SPARC vDSO shared object described by the vDSO makefile and linker scripts.

## Risks
- ABI mismatches between the selected wrapper and the userspace-visible symbol set would break time syscalls in ways that bypass the normal syscall path.

## Test/Build Signals
- Build signal is a relocation-free vDSO object with the expected exported aliases.
- Runtime signal is correct fast-path time queries from userspace without entering the kernel.
