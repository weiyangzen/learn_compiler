# Research: sources/linux/fs/proc/Makefile

## Purpose
The proc Makefile selects the object files that compose `proc.o`. It maps Kconfig symbols to implementation units and establishes the baseline set of procfs source files built into the kernel.

## Important APIs/Data Structures
There are no C APIs or data structures. Important build variables are `obj-y`, `proc-y`, and conditional expansions such as `proc-$(CONFIG_MMU)`, `proc-$(CONFIG_TTY)`, `proc-$(CONFIG_PROC_SYSCTL)`, `proc-$(CONFIG_NET)`, `proc-$(CONFIG_PROC_KCORE)`, `proc-$(CONFIG_PROC_VMCORE)`, `proc-$(CONFIG_PRINTK)`, `proc-$(CONFIG_PROC_PAGE_MONITOR)`, and `proc-$(CONFIG_BOOT_CONFIG)`.

## Control Flow
The build always includes `proc.o`. `proc-y` starts with either `nommu.o task_nommu.o` or `task_mmu.o` depending on `CONFIG_MMU`, then appends the core proc files `inode.o`, `root.o`, `base.o`, `generic.o`, `array.o`, and `fd.o`. Leaf files such as `cmdline.o`, `consoles.o`, `cpuinfo.o`, and `devices.o` are unconditionally included in this Makefile, while specialized files are added conditionally.

## Dependencies
This file depends on Kbuild variable conventions and Kconfig symbols. It also sets a targeted compiler flag, `CFLAGS_task_mmu.o += -Wno-override-init`, for the MMU task implementation outside this subset.

## Integration Points
The Makefile is the build integration point for all proc source files in this group. In this subset, it explains why `base.c`, `generic.c`, `array.c`, `fd.c`, `cmdline.c`, `consoles.c`, `cpuinfo.c`, and `devices.c` are part of the core proc object, and why `bootconfig.c` is tied to `CONFIG_BOOT_CONFIG`.

## Risks
Misplacing an object in an unconditional or conditional list changes proc ABI availability or can create unresolved symbols under certain configurations. The `proc-y` reassignment for `CONFIG_MMU` must remain intentional: it replaces the initial nommu task objects when MMU is enabled.

## Test/Build Signals
Build signals are successful links across MMU and NOMMU configurations and with optional symbols toggled. Runtime signals are the expected proc files appearing only when their object files and associated Kconfig options are enabled.
