# Research: sources/libunwind/src/coredump/_UCD_accessors.c

## Purpose
Defines the libunwind accessor vtable for coredump-backed unwinding.

## Important APIs/Data Structures
The single object is `unw_accessors_t _UCD_accessors`. It binds `find_proc_info`, `put_unwind_info`, `get_dyn_info_list_addr`, `access_mem`, `access_reg`, `access_fpreg`, `resume`, and `get_proc_name` to the coredump-specific implementations.

## Control Flow
There is no runtime control flow beyond static initialization. The file’s main role is to present a coherent callback surface to generic libunwind cursor and DWARF code.

## Dependencies
Depends on `_UCD_internal.h` for declarations of the referenced `_UCD_*` functions and the `unw_accessors_t` type.

## Integration Points
Any caller that creates a coredump address space can hand out this accessor table to generic unwinding code. It is the bridge between generic libunwind algorithms and the coredump-specific object model.

## Risks
A missing or inconsistent function binding here would break coredump unwinding globally. Because the table is static, link-time symbol mismatches are a primary failure mode.

## Test/Build Signals
Compilation verifies symbol availability. Functional tests should exercise every accessor path indirectly by unwinding a core file, resolving symbols, and fetching both integer and floating-point state.
