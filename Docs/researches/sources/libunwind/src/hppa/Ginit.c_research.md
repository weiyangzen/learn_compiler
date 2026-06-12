# Research: sources/libunwind/src/hppa/Ginit.c

## Purpose
Defines the HPPA local address-space object and its accessor callbacks for in-process unwinding.

## Important APIs/Data Structures
Key items are `unw_local_addr_space`, helper `uc_addr()`, callback implementations `put_unwind_info`, `get_dyn_info_list_addr`, `access_mem`, `access_reg`, `access_fpreg`, `get_static_proc_name`, and the initializer `hppa_local_addr_space_init()`.

## Control Flow
For non-remote-only builds, `hppa_local_addr_space_init()` zeroes the static address-space object, sets default caching policy, binds generic DWARF proc-info lookup and HPPA-specific accessors, installs `hppa_local_resume`, and flushes the cache. Accessors read/write words or registers directly from a supplied `ucontext_t`, while `get_dyn_info_list_addr()` resolves the local dynamic-info list symbol if available.

## Dependencies
Depends on `unwind_i.h`, `ucontext_t` layout, ELF proc-name helpers, and the DWARF backend.

## Integration Points
This file is the root of local HPPA unwinding. `unw_init_local()` and many other public APIs assume `unw_local_addr_space` was initialized through this path.

## Risks
Direct memory/register access against `ucontext_t` makes this code ABI-sensitive. There is also a split between integer and floating-point register handling that must stay aligned with the OS context layout.

## Test/Build Signals
Useful tests include local backtraces, direct register reads/writes against a captured context, proc-name lookup, and resume setup through `hppa_local_resume`.
