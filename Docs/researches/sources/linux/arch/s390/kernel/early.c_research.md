# Research: sources/linux/arch/s390/kernel/early.c

## Purpose
This file performs very early s390 architecture initialization before the normal kernel subsystems are fully available.

## Important APIs/data structures
The main entry point is `startup_init()`. Other important routines are `kasan_early_init()`, `init_kernel_storage_key()`, `setup_arch_string()`, `setup_topology()`, `__do_early_pgm_check()`, `setup_lowcore_early()`, `save_vector_registers()`, `setup_low_address_protection()`, `setup_access_registers()`, `setup_boot_command_line()`, and `sort_amode31_extable()`. It also defines many `early_param` ignore handlers via `decompressor_handled_param(...)`.

## Control flow
Early parameter handlers consume boot parameters that the decompressor already handled so the main kernel ignores them later. `startup_init()` then runs a strict sequence: initialize KASAN if enabled, perform early time setup, initialize storage keys, disable lockdep, sort the AMODE31 exception table, seed lowcore restart/program-check state, derive the architecture/hypervisor description string from STSI data, copy the boot command line, save vector registers for crash dumping, discover topology, detect SCLP console capabilities, enable low-address protection, clear access registers, and finally re-enable lockdep.

## Dependencies
It depends on early boot primitives across time, memory, exception tables, KASAN, STSI/sysinfo, lowcore, FPU/vector save support, SCLP, CP command support, facility detection, and boot-data plumbing.

## Integration points
This is the bridge from decompressor/boot code into the initialized kernel world. It integrates with lowcore setup, early exception handling, crash-dump save areas, topology reporting, and early console support.

## Risks
Ordering is the key risk: many steps assume earlier ones already prepared lowcore, exception tables, or memory state. `__do_early_pgm_check()` is especially critical because it is the fallback exception reporter before normal printk and full trap handling are safe.

## Test/build signals
There are no unit tests. Successful boot is the primary signal. Secondary runtime signals include sensible hardware description strings, working early exception reporting, and correct early console/SCLP detection.
