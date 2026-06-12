# Research: sources/libunwind/src/ptrace/_UPT_accessors.c

## Purpose
Assembles the ptrace backend accessor vtable. It packages the `_UPT_*` helpers into a single `unw_accessors_t` instance.

## Important APIs/Data Structures
Important data structure is global `unw_accessors_t _UPT_accessors`, whose fields point at `_UPT_find_proc_info`, `_UPT_put_unwind_info`, `_UPT_get_dyn_info_list_addr`, `_UPT_access_mem`, `_UPT_access_reg`, `_UPT_access_fpreg`, `_UPT_resume`, and `_UPT_get_proc_name`.

## Control Flow
No runtime control flow; this file is static vtable initialization.

## Dependencies
Depends on `_UPT_internal.h` and all referenced `_UPT_*` functions.

## Integration Points
This is the integration contract between generic libunwind cursor code and the ptrace backend. Any ptrace-backed address space uses this table.

## Risks
Risk is table integrity: one wrong function pointer silently misroutes a core operation.

## Test/Build Signals
Build signal is successful compilation against all referenced symbols. Runtime signal is a ptrace-backed cursor that can unwind, inspect, and resume a target correctly.
