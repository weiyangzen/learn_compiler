# Research: sources/linux/arch/powerpc/sysdev/ge/Makefile

## Purpose
Provides the GE sysdev build rule that includes the FPGA PIC implementation when `CONFIG_GE_FPGA` is enabled.

## Important APIs/Data Structures
The single declarative output is `obj-$(CONFIG_GE_FPGA) += ge_pic.o`. There are no runtime APIs or data structures here.

## Control Flow
Build control is entirely Kbuild-driven: selecting `CONFIG_GE_FPGA` causes `ge_pic.c` to be compiled into `ge_pic.o` and linked into the PowerPC sysdev objects; otherwise this subtree contributes nothing.

## Dependencies
Depends on the Kbuild variable `CONFIG_GE_FPGA` and on `ge_pic.c` being present and compilable.

## Integration Points
This Makefile is the bridge between platform configuration and the runtime GE FPGA interrupt controller driver implemented in `ge_pic.c`.

## Risks
The file is simple, so the main risk is configuration drift: if the symbol name changes or `ge_pic.c` gains new companion objects, this Makefile will silently stop matching the intended build.

## Test/Build Signals
The build signal is whether a `CONFIG_GE_FPGA=y/m` configuration actually produces and links `ge_pic.o`. There are no runtime tests described here.
