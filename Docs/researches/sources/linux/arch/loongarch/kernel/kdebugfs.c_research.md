# Research: sources/linux/arch/loongarch/kernel/kdebugfs.c

## Purpose
Creates LoongArch debugfs controls for implementation-specific CPU ordering/fill behavior and propagates state changes across CPUs.

## Important APIs/Data Structures
Key types: `dentry`, `file`, `file_operations`. Key entry points: `csr_xchg32`, `on_each_cpu`. Exported symbols: `arch_debugfs_dir`.

## Control Flow
Main functions in this unit include `csr_xchg32`, `on_each_cpu`. Initialization hooks visible in-file are `postcore_initcall(arch_kdebugfs_init);`. At postcore init the file creates debugfs knobs only when CPU capability bits advertise support, then read/write handlers reflect or broadcast new CSR-backed state across all CPUs.

## Dependencies
Direct dependencies visible in this file include `linux/init.h`, `linux/export.h`, `linux/debugfs.h`, `linux/kstrtox.h`, `asm/loongarch.h`.

## Integration Points
Integration is explicit through exported symbols `arch_debugfs_dir`, which other kernel units can bind to directly. The file also hooks into boot through `postcore_initcall(arch_kdebugfs_init);`. Integration is mainly through nearby architecture code that includes this header or links this object into the LoongArch kernel image.

## Risks
The file sits close to architecture bring-up and ABI boundaries, so small definition changes can have system-wide effects.

## Test/Build Signals
Useful signals are successful compile/link plus subsystem-specific runtime paths exercising the exported hooks. Because the file registers init hooks, boot logs and init sequencing are direct validation points.
