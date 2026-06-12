# Research: sources/linux/include/linux/init.h

## Purpose
Defines kernel initialization/exit section annotations, initcall registration levels, setup-parameter registration, and early boot entry points.

## Important APIs/Data Structures
Macros include `__init`, `__initdata`, `__exit`, `__ref`, initcall level macros (`early_initcall` through `late_initcall`), `module_init`, `module_exit`, `__setup`, and `early_param`. It declares initcall section boundaries, boot command-line storage, setup functions, and `struct obs_kernel_param`.

Structures: `struct file_system_type`, `struct obs_kernel_param`.
Typedefs: `initcall_t`, `exitcall_t`, `initcall_entry_t`, and `ctor_fn_t` define boot-time callback and initcall-entry representations.
Representative macros/constants: `__init`, `__initdata`, `__initconst`, `__exitdata`, `__exit_call`, `__ref`, `__refdata`, `__refconst`, `__exitused`, `__exit`, `__meminit`, `__meminitdata`, `__meminitconst`, `__HEAD`, `__INIT`, `__FINIT`, `__INITDATA`, `__INITRODATA`.
Representative prototypes/inlines: `extern int do_one_initcall(initcall_t fn);`; `void setup_arch(char **);`; `void prepare_namespace(void);`; `void __init init_rootfs(void);`; `void init_IRQ(void);`; `void time_init(void);`; `void poking_init(void);`; `void pgtable_cache_init(void);`.

## Control Flow
Annotated code/data is placed in special linker sections; initcall macros create section entries; boot code parses setup parameters and executes initcall levels in order, later freeing init memory where allowed.

## Dependencies
- Direct includes: `linux/build_bug.h`, `linux/compiler.h`, `linux/stringify.h`, `linux/types.h`.
- Configuration gates observed: `CONFIG_HAVE_ARCH_PREL32_RELOCATIONS`, `CONFIG_LTO_CLANG`, `CONFIG_MEMORY_HOTPLUG`.

## Integration Points
Central to linker scripts, module builds, boot command-line parsing, architecture setup, rootfs/namespace preparation, and section mismatch checking.

## Risks
Wrong annotations can cause use-after-free of init memory or section mismatch warnings. Initcall order is observable, so moving levels can break dependencies.

## Test/Build Signals
This report was produced from header-level inspection only. Build signals to watch are compile coverage for all including drivers, configuration combinations that select the conditional stubs, section/lifetime warnings for init-only annotations where present, and ABI-facing changes to exported names, struct layouts, sysfs attributes, netlink fields, or input/IIO event codes. For this file specifically, section mismatch warnings and initcall ordering regressions are the strongest signals.
