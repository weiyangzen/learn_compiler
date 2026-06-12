# Research: sources/libunwind/src/sh/Ginit.c

## Purpose
This `sh` architecture source provides the exported unwind behavior for `Ginit.c`. It is part of the target-dependent layer that adapts libunwind's cursor, register, or stepping logic to `sh`.

## Important APIs/Data Structures
Exports/labels: `uc_addr`, `tdep_uc_addr`, `put_unwind_info`, `get_dyn_info_list_addr`, `access_mem`, `access_reg`, `access_fpreg`, `get_static_proc_name`, and `sh_local_addr_space_init`. Direct includes: `stdlib.h`, `string.h`, and `unwind_i.h`. Key data structures visible here: `unw_addr_space_t`, and `ucontext_t`.

## Control Flow
The implementation centers on register-location dispatch: it selects the right saved location or scratch slot for a requested register, then reads or writes through DWARF accessors.

## Dependencies
Source-level dependencies are `stdlib.h`, `string.h`, and `unwind_i.h`. It depends on the internal DWARF engine for register locations, CFA/IP tracking, or state application. It also depends on core libunwind cursor and accessor APIs. OS ABI structures and signal machinery are part of the contract.

## Integration Points
Downstream callers bind to `uc_addr`, `tdep_uc_addr`, `put_unwind_info`, and `get_dyn_info_list_addr`. Signal and context structures tie the code to kernel or libc ABI layouts. Build flags select whether the translation unit participates in local-only or full local/remote builds.

## Risks
Incorrect structure offsets or signal-frame detection will corrupt cursor state instead of failing cleanly.

## Test/Build Signals
Conditional compilation around `UNW_LOCAL_ONLY` indicates this file is exercised through local-backend build variants. Embedded `Debug(...)` traces provide runtime diagnostics when unwind behavior is validated manually.
