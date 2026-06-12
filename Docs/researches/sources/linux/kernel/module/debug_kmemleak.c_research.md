# Research: sources/linux/kernel/module/debug_kmemleak.c

## Purpose
This file integrates loaded module memory with kmemleak. It marks module memory ranges that should not be recursively scanned for pointers, reducing false positives and unnecessary scanning.

## Important APIs/Data Structures
The only exported internal helper is `kmemleak_load_module(const struct module *mod, const struct load_info *info)`. It iterates `for_each_mod_mem_type(type)` over `mod->mem[type]`, using `MOD_DATA`, `MOD_INIT_DATA`, `module_memory.is_rox`, and `kmemleak_no_scan()`.

## Control Flow
When the module loader has moved a module into final memory, it calls `kmemleak_load_module()`. The helper skips writable data memory (`MOD_DATA` and `MOD_INIT_DATA`) and memory already marked ROX, then asks kmemleak not to scan other module memory blocks.

## Dependencies
The file depends on `linux/module.h`, `linux/kmemleak.h`, and `internal.h`. It is compiled only under `CONFIG_DEBUG_KMEMLEAK` according to the Makefile; otherwise `internal.h` supplies an empty inline stub.

## Integration Points
`layout_and_allocate()` in `main.c` calls `kmemleak_load_module(mod, info)` after `move_module()` returns the final module pointer. This positions kmemleak tagging after memory allocation but before normal module execution.

## Risks
The filtering logic must match module memory semantics. Marking too much memory as no-scan could hide leaks reachable only through module text/rodata metadata, while scanning executable or read-only ranges can produce noise and cost.

## Test/Build Signals
Build inclusion is controlled by `CONFIG_DEBUG_KMEMLEAK`. Runtime signal is indirect: kmemleak reports should not be polluted by module code/rodata blocks that are not meaningful pointer containers.
