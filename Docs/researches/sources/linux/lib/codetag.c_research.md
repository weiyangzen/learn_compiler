# Research: sources/linux/lib/codetag.c

## Purpose
`codetag.c` manages code tag types and their per-module tag ranges. It supports iterating code tags, registering tag types, loading/unloading module tag sections, and delegating special module section allocation/freeing to tag-type callbacks.

## Important APIs and Data Structures
- Public APIs include `codetag_register_type()`, `codetag_get_ct_iter()`, `codetag_next_ct()`, `codetag_lock_module_list()`, `codetag_trylock_module_list()`, and `codetag_to_text()`.
- Module integration APIs under `CONFIG_MODULES`: `codetag_needs_module_section()`, `codetag_alloc_module_section()`, `codetag_free_module_sections()`, `codetag_module_replaced()`, `codetag_load_module()`, and `codetag_unload_module()`.
- Core structures: `struct codetag_type`, `struct codetag_range`, and `struct codetag_module`.
- Registry state: global `codetag_types` list protected by `codetag_lock`; each type has an IDR and `mod_lock`.

## Control Flow
Registering a type allocates `struct codetag_type`, initializes its IDR/lock, loads built-in tags by resolving section start/stop symbols, and links the type globally. Iteration requires the type module-list read lock and walks IDR entries by module ID and tag-size increments. Module load discovers a section range, allocates a `codetag_module`, calls optional load callbacks, updates count, and stores it in the IDR. Unload waits for pending RCU frees, removes the module entry, calls optional unload/free callbacks, and adjusts counts.

## Dependencies
The file depends on codetag declarations, IDR, kallsyms/module symbol lookup, seq buffers, slab/vmalloc helpers, rwsems, mutexes, and module infrastructure.

## Integration Points
Code tagging facilities such as allocation or profiling tag types register descriptors here. Module loader code asks whether codetag sections need special allocation and notifies this file on module load/unload/replacement.

## Risks
- Symbol lookup for `__start`/`__stop` section names must match linker/module naming exactly.
- Iterators require callers to hold `mod_lock`; failing to lock risks IDR/module lifetime races.
- Callback failures during module load must correctly unwind IDR state and allocated module wrappers.
- `kvfree_rcu_barrier()` on unload can be expensive but is needed for tag users with RCU-delayed frees.

## Test/Build Signals
- Build with and without `CONFIG_MODULES`.
- Tests should register fake tag types, iterate built-in and module ranges, exercise empty ranges, load callback failure, unload cleanup, section allocation callbacks, and concurrent iterator locking.
- Text formatting tests should cover built-in and module tag output.
