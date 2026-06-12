# Research: sources/linux/arch/x86/kernel/fpu/Makefile

## Purpose
This makefile assembles the x86 FPU support subsystem by listing the object files that always participate in the FPU build.

## Important APIs/data structures
- `obj-y += init.o bugs.o core.o regset.o signal.o xstate.o`: ordered object list for built-in x86 FPU support.

## Control flow
- Kbuild includes this makefile during x86 kernel compilation.
- The listed objects are always built into the architecture FPU subsystem when this directory is enabled.

## Dependencies
- Kbuild itself and the referenced source files in the same directory.

## Integration points
- Defines the composition of the x86 FPU subsystem and implicitly documents that `xstate.o` is a required companion even though it was not part of this work item.

## Risks
- Object ordering issues are low risk here but missing entries would silently drop FPU functionality from the architecture build.
- The file does not express optional compilation granularity; feature gating is pushed down into C sources and headers.

## Test/build signals
- Build success requires all listed objects to compile and link.
- Any unresolved symbol among the FPU implementation files usually surfaces immediately during the architecture link step.
