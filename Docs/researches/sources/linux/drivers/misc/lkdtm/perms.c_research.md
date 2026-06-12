# Research: sources/linux/drivers/misc/lkdtm/perms.c

## Purpose
This LKDTM category tests kernel memory permission enforcement: read-only data, text write protection, executable permission boundaries, NULL execution/access, and kernel/user address separation.

## Important APIs/Data Structures
The file defines `data_area`, `rodata`, `ro_after_init`, and executable helper functions such as `do_nothing()`, `do_overwritten()`, and `do_almost_nothing()`. `execute_location()` and `execute_user_location()` are the central execution probes. Function descriptor helpers support architectures that use descriptors.

## Control Flow
`lkdtm_perms_init()` stores a runtime `do_nothing` pointer and proves `__ro_after_init` remains writable during init. Individual crashtypes write to rodata/text/function descriptors, copy code into data/stack/kmalloc/vmalloc memory then execute it, execute rodata/user/NULL addresses, or directly access userspace/NULL from kernel context. Survival logs `FAIL`.

## Dependencies
It depends on slab, vmalloc, memory mapping, user access helpers, cache flushing, architecture sections, function descriptor support, and CFI annotations for deliberate invalid indirect calls.

## Integration Points
`perms_crashtypes` is registered by LKDTM core. `lkdtm_rodata_do_nothing()` is declared in `lkdtm.h` and used to test rodata execution.

## Risks
This file deliberately violates W^X, rodata, SMAP/PAN-style access rules, and NULL protections. Architecture-specific instruction cache and function descriptor behavior can affect observability.

## Test/Build Signals
Expected results are faults or protection reports before `FAIL`. XFAIL is used when a function descriptor test is not applicable. Permission behavior depends heavily on architecture and kernel hardening configuration.
