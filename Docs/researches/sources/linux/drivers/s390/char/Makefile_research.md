# Research: sources/linux/drivers/s390/char/Makefile

## Purpose
`drivers/s390/char/Makefile` maps s390 character-driver Kconfig symbols to built objects and applies instrumentation exceptions for early SCLP code. It is the build integration point for terminal, console, HMC, tape, VM, monitor, crash-dump, and ultravisor character drivers.

## Important APIs/Data Structures
This is makefile build metadata. It unconditionally builds shared console/control infrastructure such as `ctrlchar.o`, `keyboard.o`, `defkeymap.o`, and several SCLP core objects. Conditional object rules include `con3215.o` for `CONFIG_TN3215`, `raw3270.o con3270.o` for `CONFIG_TN3270`, `fs3270.o` for `CONFIG_TN3270_FS`, and `hmcdrv.o` for `CONFIG_HMC_DRV`.

Composite objects include `tape_s390-objs` and `hmcdrv-objs`, with HMC drive composed from `hmcdrv_mod.o`, `hmcdrv_dev.o`, `hmcdrv_ftp.o`, `hmcdrv_cache.o`, `diag_ftp.o`, and `sclp_ftp.o`.

## Control Flow
During kernel build, kbuild evaluates configuration variables and appends matching objects to `obj-y` or `obj-m`. Early SCLP core has ftrace, GCOV, KCOV, UBSAN, KASAN, fortify, and expoline adjustments because it is used in early setup contexts.

## Dependencies
The file depends on Kconfig symbols from the same directory and broader kernel configuration. It relies on kbuild composite-object naming and sanitizer/instrumentation variables.

## Integration Points
Kconfig controls which objects this Makefile emits. The listed C files in this work item are connected here: `con3215.c`, `con3270.c`, `ctrlchar.c`, `defkeymap.c`, `fs3270.c`, and HMC drive components become build outputs according to their symbols.

## Risks
Incorrect object grouping can cause unresolved symbols or duplicate module ownership. Early SCLP instrumentation flags are sensitive because instrumented early code can run before supporting runtime infrastructure exists. Moving `ctrlchar.o` or `defkeymap.o` behind the wrong config can break both 3215 and 3270 terminal input.

## Test/Build Signals
Build validation should include configurations with 3215, 3270, fullscreen 3270, HMC drive, tape, and VM drivers both built-in and modular where allowed. Link success of the composite `hmcdrv` and absence of sanitizer/ftrace instrumentation on early SCLP core are key signals.
