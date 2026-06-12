# Research: sources/linux/arch/arc/plat-tb10x/Makefile

## Purpose
This Makefile adds the TB10x platform object and the platform-local include path to the ARC build.

## Important APIs/data structures
- `KBUILD_CFLAGS += -Iarch/arc/plat-tb10x/include` injects the platform include directory.
- `obj-y += tb10x.o` unconditionally includes the machine-description object when the directory is built.

## Control flow
- The include path is appended during directory evaluation, then `tb10x.o` is compiled and linked into the built-in objects.

## Dependencies
- Depends on higher-level ARC Kbuild logic to include the directory.
- Supplies headers needed by the TB10x platform source or related code under this directory.

## Integration points
- This file is the only local place where TB10x-specific headers are made visible through compiler flags.

## Risks
- Incorrect include-path management could break local header resolution in a way that is easy to miss until compilation.

## Test/build signals
- Build success requires both the extra include path and `tb10x.o` to resolve cleanly.
