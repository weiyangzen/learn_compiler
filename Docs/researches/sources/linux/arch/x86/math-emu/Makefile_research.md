# Research: sources/linux/arch/x86/math-emu/Makefile

## Purpose
Builds the legacy `wm-FPU-emu` software x87 emulator for x86, defining compiler/assembler flags and the full object list for the subsystem.

## Important APIs/Data Structures
The key build variables are `ccflags-y`, `asflags-y`, `C_OBJS`, `A_OBJS`, and `obj-y`. The optional `proto` target regenerates `fpu_proto.h` from C sources with `cproto -e -DMAKING_PROTO`.

## Control Flow
There is no runtime flow; build flow is straightforward. The Makefile collects C and assembly objects into `obj-y`, injects `-DPARANOID`, optional debug flags, `-fno-builtin`, and `$(MATH_EMULATION)`, then lets the kernel build system compile and link them.

## Dependencies
Depends on the kernel kbuild environment, the listed source files, and `cproto` if the developer uses the `proto` regeneration target.

## Integration Points
This file is the subsystem manifest: every emulator source must appear in either `C_OBJS` or `A_OBJS` to participate in the build. It also documents which files are considered generated-interface sources versus implementation files.

## Risks
Object lists can easily drift from source reality, especially because `fpu_proto.h` is manually regenerable rather than obviously auto-generated in normal builds. The hardcoded `PARANOID` define means some internal consistency checks are expected to remain compiled in.

## Test/Build Signals
The strongest signal is the explicit object inventory and the `proto` target. A successful build proves the selected emulator sources and assembler helpers still agree on interfaces.
