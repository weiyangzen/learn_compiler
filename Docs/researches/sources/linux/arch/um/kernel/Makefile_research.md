# Research: sources/linux/arch/um/kernel/Makefile

## Purpose
- Builds the UML kernel core objects and the generated config/capability helper sources while explicitly disabling KCOV instrumentation for this architecture-specific code.

## Important APIs/Data Structures
- Build-time object/rule declarations include `always-$(KBUILD_BUILTIN) = vmlinux.lds`, `obj-y  = config.o exec.o exitcode.o irq.o ksyms.o mem.o \`, `obj-y + = load_file.o`, `obj-$(CONFIG_BLK_DEV_INITRD) + = initrd.o`, `obj-$(CONFIG_GPROF)	+ = gprof_syms.o`, `obj-$(CONFIG_OF) + = dtb.o`, `obj-$(CONFIG_EARLY_PRINTK) + = early_printk.o`, `obj-$(CONFIG_STACKTRACE) + = stacktrace.o`.

## Control Flow
- Kbuild evaluates the object lists and conditional `obj-*` assignments to decide which UML kernel sources participate in this directory build.
- Custom rules then materialize generated artifacts such as `always-$(KBUILD_BUILTIN) = vmlinux.lds`, `obj-y  = config.o exec.o exitcode.o irq.o ksyms.o mem.o \`, `obj-y + = load_file.o`, `obj-$(CONFIG_BLK_DEV_INITRD) + = initrd.o`, `obj-$(CONFIG_GPROF)	+ = gprof_syms.o`, `obj-$(CONFIG_OF) + = dtb.o` before normal compilation continues.

## Dependencies
- Kernel-core dependencies show how this file plugs UML into generic Linux subsystems such as memory management, IRQ handling, boot parameter parsing, or procfs.
- Build dependencies are expressed through `always-$(KBUILD_BUILTIN) = vmlinux.lds`, `obj-y  = config.o exec.o exitcode.o irq.o ksyms.o mem.o \`, `obj-y + = load_file.o`, `obj-$(CONFIG_BLK_DEV_INITRD) + = initrd.o`, `obj-$(CONFIG_GPROF)	+ = gprof_syms.o`, `obj-$(CONFIG_OF) + = dtb.o` rather than C includes.

## Integration Points
- It plugs into the wider UML architecture by being called from boot, scheduler, memory, or subsystem code rather than by exporting a standalone public API.

## Risks
- Interrupt and event ordering matter; races around pending state, suspension, or asynchronous wakeups would likely manifest as lost or duplicated work.
- Memory-layout assumptions are sensitive here, so off-by-one ranges, stale sync markers, or wrong protection bits can turn into hard-to-debug guest faults.
- The main hazard is silent drift: a renamed object, section, or wrapper assumption can break the architecture build or produce subtle link-time layout regressions.

## Test/Build Signals
- Build inclusion is visible through `always-$(KBUILD_BUILTIN) = vmlinux.lds`, `obj-y  = config.o exec.o exitcode.o irq.o ksyms.o mem.o \`, `obj-y + = load_file.o`, `obj-$(CONFIG_BLK_DEV_INITRD) + = initrd.o`, `obj-$(CONFIG_GPROF)	+ = gprof_syms.o`, `obj-$(CONFIG_OF) + = dtb.o`, `obj-$(CONFIG_EARLY_PRINTK) + = early_printk.o`, `obj-$(CONFIG_STACKTRACE) + = stacktrace.o`.
- The practical build signal is whether the listed objects and generated files are produced without Kbuild rule failures.
