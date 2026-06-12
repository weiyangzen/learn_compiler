# Research: sources/linux/arch/arm/kernel/armksyms.c

## Purpose
This file exists to export ARM architecture helper symbols to loadable modules. It does not implement the helpers itself; instead it centralizes `EXPORT_SYMBOL()` declarations for libgcc helpers, uaccess helpers, string/memory routines, bitops, tracing hooks, and optional SMCCC or phys/virt patch support.

## Important APIs/Data Structures
Important callable entry points or symbols in this file include `arm_delay_ops`, `csum_partial`, `csum_partial_copy_from_user`, `csum_partial_copy_nocheck`, `__csum_ipv6_magic`, `__raw_readsb`, `__raw_readsw`, `__raw_readsl`, `__raw_writesb`, `__raw_writesw`. Important data and compile-time interfaces include macros such as none in this file and imported headers `<linux/export.h>`, `<linux/sched.h>`, `<linux/string.h>`, `<linux/delay.h>`, `<linux/in6.h>`, `<linux/syscalls.h>`.

## Control Flow
There is almost no runtime control flow because the file is declarative. The meaningful flow is compile-time: conditional blocks like `#ifndef __raw_readsb`, `#ifndef __raw_readsw`, `#ifndef __raw_readsl`, `#ifndef __raw_writesb`, `#ifndef __raw_writesw`, `#ifndef __raw_writesl`, `#ifdef CONFIG_MMU`, `#ifdef __ARMEB__`, `#ifdef CONFIG_AEABI`, `#ifdef CONFIG_FUNCTION_TRACER` gate which `EXPORT_SYMBOL()` lines become visible for MMU, endianness, AEABI, tracing, or SMCCC configurations.

## Dependencies
Direct header dependencies are `<linux/export.h>`, `<linux/sched.h>`, `<linux/string.h>`, `<linux/delay.h>`, `<linux/in6.h>`, `<linux/syscalls.h>`, `<linux/uaccess.h>`, `<linux/io.h>`, `<linux/arm-smccc.h>`, `<asm/checksum.h>`. Preprocessor conditions `#ifndef __raw_readsb`, `#ifndef __raw_readsw`, `#ifndef __raw_readsl`, `#ifndef __raw_writesb`, `#ifndef __raw_writesw`, `#ifndef __raw_writesl`, `#ifdef CONFIG_MMU`, `#ifdef __ARMEB__` show additional build-time dependencies on configuration or architecture mode.

## Integration Points
The primary integration points are the exported module symbols `arm_delay_ops`, `csum_partial`, `csum_partial_copy_from_user`, `csum_partial_copy_nocheck`, `__csum_ipv6_magic`, `__raw_readsb`, `__raw_readsw`, `__raw_readsl`, `__raw_writesb`, `__raw_writesw`, `__raw_writesl`, `strchr`. Any loadable ARM module that expects those helpers to resolve at link/load time depends on this file being compiled and the related config gates being enabled.

## Risks
The main risk is ABI drift for modules: forgetting to export a helper, exporting the wrong symbol under a config gate, or changing architecture helpers without matching exports can break out-of-tree or modular in-tree consumers at load time.

## Test/Build Signals
Build coverage is tied to `CONFIG_MODULES`, which adds `armksyms.o`. The strongest signal is successful module linking/loading for consumers of `arm_delay_ops`, `csum_partial`, `csum_partial_copy_from_user`, `csum_partial_copy_nocheck`, `__csum_ipv6_magic`, `__raw_readsb`, `__raw_readsw`, `__raw_readsl`, `__raw_writesb`, `__raw_writesw` under the relevant configs such as MMU, AEABI, tracing, and SMCCC.
