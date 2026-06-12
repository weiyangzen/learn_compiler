# Research: sources/linux/arch/arm/kernel/Makefile

## Purpose
This file is the ARM kernel subdirectory build manifest. It selects which objects are compiled into `arch/arm/kernel/` based on Kconfig symbols, and it also injects a few per-object compile flags for special cases such as ftrace, unwind handling, and the very-early inflate path.

## Important APIs/Data Structures
Key build data in this file are the object lists such as `return_address.o`, `atags_parse.o`, `atags_proc.o`, `atags_compat.o`, `entry-v7m.o`, `v7m.o`, `entry-armv.o`, `bugs.o`, `cacheinfo.o`, `cpuidle.o`, plus targeted flag overrides like `CFLAGS_REMOVE_ftrace.o`, `KASAN_SANITIZE_stacktrace.o`, and `CPPFLAGS_vmlinux.lds`. Those variables are the effective APIs: other parts of Kbuild consume them to decide which ARM kernel objects exist and how they are compiled.

## Control Flow
Control flow is expressed through Kbuild conditionals rather than runtime branches. Conditionals such as none in this file decide which objects are appended to `obj-y` or `obj-$(CONFIG_...)`, and those selections determine which runtime ARM subsystems are present in the final image.

## Dependencies
Its dependencies are Kbuild variables and Kconfig symbols rather than C headers. The file is tightly coupled to conditions like none in this file and to object files located in the same `arch/arm/kernel/` directory.

## Integration Points
This file integrates with the rest of the tree by deciding whether key ARM kernel components are built at all. For this subset, it is the integration point that pulls in `arch_timer.o` under `CONFIG_ARM_ARCH_TIMER`, `armksyms.o` under `CONFIG_MODULES`, and many adjacent architecture features through `obj-$(CONFIG_...)` assignments.

## Risks
Risk is mostly configuration skew. A wrong `obj-$(CONFIG_...)` guard, missing per-object flag, or ordering change can silently drop ARM features from the build or compile them with instrumentation that is unsafe in early boot or unwind-sensitive code.

## Test/Build Signals
Build signals are explicit in the object map `return_address.o`, `atags_parse.o`, `atags_proc.o`, `atags_compat.o`, `entry-v7m.o`, `v7m.o`, `entry-armv.o`, `bugs.o`, `cacheinfo.o`, `cpuidle.o`, `dma.o`, `fiq.o` and the config guards none in this file. Any ARM kernel build, `oldconfig` change, or object-level compile failure in this directory will exercise this manifest immediately.
