# Research: sources/linux/scripts/ipe/polgen/Makefile

## Purpose
This Kbuild makefile declares the IPE `polgen` host utility and supplies include paths needed to generate a boot policy C file.

## Important APIs/Data Structures
`hostprogs-always-y := polgen` requests an always-built host binary. `HOST_EXTRACFLAGS` adds `$(srctree)/include` and `$(srctree)/include/uapi`.

## Control Flow
Kbuild compiles `polgen.c` into a host program whenever this directory is visited. The extra include flags allow generated output or compilation to reference kernel and UAPI include paths.

## Dependencies
It depends on the Kbuild hostprogs infrastructure, the local `polgen.c`, and kernel include directories.

## Integration Points
The built `scripts/ipe/polgen/polgen` executable is used by IPE build rules to convert an optional policy input into C source containing `ipe_boot_policy`.

## Risks
Include path assumptions must remain valid from object-directory builds. Because it is always built, host compiler issues in `polgen.c` can affect script build readiness even when IPE policy input is absent.

## Test/Build Signals
Signals are successful host compilation of `polgen` and availability of the executable for IPE policy generation.
