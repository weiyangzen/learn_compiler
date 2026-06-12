# Research: sources/gcc/libvtv/vtv_rts.cc

## Purpose
This is the main VTV runtime implementation. It owns the public registration, verification, permission-toggling, page-counting, and failure-reporting logic that the compiler-inserted hooks call at startup and at each protected virtual dispatch site.

## Important APIs/Data Structures
- Public entry points are `__VLTChangePermission`, `__VLTRegisterSet`, `__VLTRegisterPair`, `__VLTVerifyVtablePointer` and their debug variants, plus `__VLTDumpStats`.
- Core data structures are `vtv_sets`/`vtv_set` from `vtv_set.h`, the symbol-unification map `s2s` from `vtv_map.h`, the protected section cache `vtv_sect_info_cache`, and the tagged-pointer convention using `SET_HANDLE_HANDLE_BIT`.
- Important helpers include `read_section_offset_and_length`, `dl_iterate_phdr_callback` or `iterate_modules`, `vtv_unprotect_vtable_vars`, `vtv_protect_vtable_vars`, `init_set_symbol[_debug]`, `register_set_common`, and `register_pair_common`.

## Control Flow
At startup or before registration waves, `__VLTChangePermission(__VLTP_READ_WRITE)` takes the global mutex, makes the `.vtable_map_vars` sections writable, initializes the custom allocator, and unprotects allocator-owned pages.
Compiler-generated constructor code then calls `__VLTRegisterPair` and `__VLTRegisterSet`. Those functions canonicalize the symbolic map key, create or resize the associated set, and insert one or many real vtable pointers.
At steady state, each instrumented virtual callsite invokes `__VLTVerifyVtablePointer`, which decodes whether the map variable points directly to a set or indirectly to the canonical handle, checks membership in the appropriate set, and on failure calls the fail hook.
When switching back to read-only, `__VLTChangePermission(__VLTP_READ_ONLY)` protects allocator pages, re-protects all discovered `.vtable_map_vars` sections, and releases the mutex.

## Dependencies
It depends on `vtv_utils.h`, `vtv_malloc.h`, `vtv_set.h`, `vtv_map.h`, `vtv_rts.h`, `vtv_fail.h`, `vtv-change-permission.h`, gthread mutex support, OS loader/introspection APIs (`dl_iterate_phdr` or Windows module enumeration), `mprotect`, and optionally glibc's `__fortify_fail`.

## Integration Points
This file is the integration hub for the whole subsystem. Compiler-emitted constructors call the registration APIs, each instrumented virtual callsite calls the verify API, tests replace `__vtv_verify_fail`, the allocator backs all runtime-owned hash structures, and the loader-walking logic enforces read-only protections on both metadata pages and compiler-emitted map variables.

## Risks
- The protected-section discovery code is highly platform- and ABI-specific; small linker or loader differences can break permission management.
- The tagged-pointer convention for multiple copies of the same map variable is subtle and must stay consistent with both `vtv_fail.cc` and compiler-emitted expectations.
- The file also contains full fail-path implementations that overlap with `vtv_fail.cc`, which increases the risk of code drift or duplicate symbol definitions depending on how the library is assembled.
- Concurrency support is intentionally limited: the comments in `vtv_set.h` describe only one concurrent writer at a time, and this runtime enforces that through a coarse permission-change mutex.

## Test/Build Signals
The strongest signals are the registration stress tests, the mempool tests, the attack tests that intentionally trip `__vtv_verify_fail`, and the `thunk_vtable_map_attack.cc` case that verifies `.vtable_map_vars` pages are actually read-only after setup.
