# Research: sources/linux/arch/microblaze/kernel/microblaze_ksyms.c

## Purpose
Exports MicroBlaze-specific low-level helpers and libgcc-style routines to loadable modules and other kernel code.

## Important APIs/Data Structures
The file mainly consists of `EXPORT_SYMBOL()` declarations for `_mcount`, `__copy_tofrom_user`, `memcpy`, `memmove`, `mbc`, arithmetic helpers such as `__divsi3` and `__mulsi3`, and manager hooks like `xmb_manager_register`.

## Control Flow
There is no runtime logic beyond symbol export. Kbuild links this object so that the named functions and data become visible to modules.

## Dependencies
Depends on the presence of the exported routines in assembly/C files elsewhere in the MicroBlaze port.

## Integration Points
This is the architecture symbol-export surface for modules, tracing, memory helpers, and specialized Xilinx manager features.

## Risks
Exporting low-level internals such as `mbc` and arithmetic helpers expands the module ABI surface, making future internal refactors more constrained.

## Test/Build Signals
Build signal is the list of `EXPORT_SYMBOL()` directives. Runtime impact appears when modules resolve these names successfully.
