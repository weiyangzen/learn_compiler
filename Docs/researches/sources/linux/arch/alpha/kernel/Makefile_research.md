# Research: sources/linux/arch/alpha/kernel/Makefile

## Purpose
Selects the Alpha kernel object graph for generic and board-specific builds, wiring core logic, IRQ, console, audit, and error-support objects into the final image.

## Important APIs/Data Structures
- Important build data are the `obj-y`, `obj-$(CONFIG_...)`, `always-*`, `asflags-y`, and `ccflags-y` assignments.

## Control Flow
- Kbuild evaluates CONFIG guards top-to-bottom to decide which Alpha objects become part of `obj-y` or conditional `obj-*` lists.
- The generic-kernel branch pulls in multiple chipset and board files together, while the non-generic branch keeps them individually selected by platform symbols.

## Dependencies
- Depends on Kbuild variables such as `CONFIG_ALPHA_GENERIC`, `CONFIG_PCI`, `CONFIG_SMP`, and related board/chipset symbols.

## Integration Points
- Acts as the integration root for the entire `arch/alpha/kernel` directory by deciding which objects feed the final image.

## Risks
- Misplacing an object under the wrong CONFIG guard can cause link failures, missing platform support, or dead code in generic builds.

## Test/Build Signals
- Direct build signal: Kbuild object lists and CONFIG guards in this file determine whether each Alpha object is compiled.
- Conditional object selection exposes coverage through board/chipset-specific Alpha build targets.
