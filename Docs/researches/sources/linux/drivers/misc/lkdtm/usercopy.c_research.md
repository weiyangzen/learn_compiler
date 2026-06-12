# Research: sources/linux/drivers/misc/lkdtm/usercopy.c

## Purpose
This LKDTM category tests hardened usercopy checks for slab object bounds, slab usercopy whitelists, stack frame boundaries, vmalloc/folio page spans, and attempts to copy kernel text.

## Important APIs/Data Structures
Important state includes volatile `unconst`, volatile `cache_size`, `whitelist_cache`, and `test_text`. It uses `copy_to_user()`, `copy_from_user()`, `vm_mmap()`, `vm_munmap()`, `kmem_cache_create_usercopy()`, `kmalloc()`, `vmalloc()`, and `folio_alloc()`.

## Control Flow
Helpers first perform a legal copy, then a copy that should violate a hardened usercopy rule. `do_usercopy_stack()` distinguishes current-frame, stale-frame, and beyond-stack cases. `do_usercopy_slab_size()` checks whole-object bounds, while `do_usercopy_slab_whitelist()` checks the cache's allowed window. Other tests copy from vmalloc, folio, or kernel text regions.

## Dependencies
It depends on user memory mapping, slab usercopy metadata, task stack helpers, highmem/folio APIs, vmalloc, and `CONFIG_HARDENED_USERCOPY`.

## Integration Points
`lkdtm_usercopy_init()` creates the whitelist cache and `lkdtm_usercopy_exit()` destroys it; both are invoked by `core.c`. `usercopy_crashtypes` registers all usercopy tests.

## Risks
All bad-copy paths are intentional hardening violations. If hardening is disabled or ineffective, the tests can expose kernel memory or corrupt stack/slab memory. Compiler optimization is deliberately obscured with `unconst` and helper calls.

## Test/Build Signals
Expected protected behavior is an Oops or usercopy warning before `FAIL`. Surviving bad copies produce expected-config diagnostics for `CONFIG_HARDENED_USERCOPY` and the `hardened_usercopy` boot parameter.
