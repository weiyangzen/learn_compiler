# Research: sources/linux/arch/mips/alchemy/devboards/Makefile

## Purpose
This Makefile declares the compilation units that make up Alchemy development-board support. It defines which board support sources are always linked and which are conditional on power-management support.

## Important APIs/Data Structures
- `obj-y += bcsr.o platform.o db1000.o db1200.o db1300.o db1550.o db1xxx.o` makes the common CPLD, platform, and board-family files unconditional for this directory.
- `obj-$(CONFIG_PM) += pm.o` conditionally adds the suspend/sysfs helper only when kernel PM is enabled.

## Control Flow
There is no runtime control flow. The file participates in Kbuild resolution: when the enclosing architecture support is selected, these objects are linked into the kernel or omitted according to `CONFIG_PM`.

## Dependencies
- Kbuild infrastructure.
- The source files listed here must each compile cleanly under the selected configuration.

## Integration Points
This file is the build-time integration hub for Alchemy development boards. Any new board support file or board PM helper must be added here or it will never be linked.

## Risks
- Missing an object here causes silent feature loss rather than a compile error if no other object references its symbols.
- Making `pm.o` unconditional would introduce dead code and extra dependencies on kernels without PM.

## Test/Build Signals
- The primary signal is successful `arch/mips/alchemy/devboards` compilation and linkage.
- `CONFIG_PM=y` should produce `pm.o`; `CONFIG_PM=n` should omit it cleanly.
