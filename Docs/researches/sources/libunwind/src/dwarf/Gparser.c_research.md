# Research: sources/libunwind/src/dwarf/Gparser.c

## Purpose
Implements the DWARF CFI state machine that turns proc-info unwind metadata into concrete register locations, frame transitions, caches, and iterable register-state ranges.

## Important APIs/Data Structures
Key exports are `dwarf_step()`, `dwarf_make_proc_info()`, `dwarf_reg_states_iterate()`, `dwarf_apply_reg_state()`, and `dwarf_flush_rs_cache()`. Important helpers include `run_cfi_program()`, `fetch_proc_info()`, `setup_fde()`, `parse_fde()`, `apply_reg_state()`, `find_reg_state()`, and the `dwarf_rs_cache` machinery.

## Control Flow
The file first interprets CFI opcodes through `run_cfi_program()`, mutating a `dwarf_state_record_t`. `fetch_proc_info()` resolves the current frame’s unwind source via dynamic or static lookup. `setup_fde()` and `parse_fde()` build the current register-state recipe, which `apply_reg_state()` evaluates into new cursor locations and the caller’s next IP/CFA. To avoid repeated parsing, `find_reg_state()` uses per-address-space or per-thread caches keyed by IP. It also supports iteration over all register-state ranges in an FDE and AArch64 PAC stripping.

## Dependencies
Depends heavily on `dwarf_i.h`, `libunwind_i.h`, `Gexpr.c`, target-dependent hooks such as `tdep_fetch_frame()`, `tdep_stash_frame()`, `tdep_cache_frame()`, and optional AArch64 pointer-auth helpers.

## Integration Points
This is the heart of generic DWARF unwinding. Architecture backends wrap its cursor operations, and proc-info search results from `Gfind_proc_info-lsb.c` feed directly into it.

## Risks
This file is complex and stateful: cache invalidation, signal-frame handling, CFI interpretation, and expression evaluation all converge here. Bugs can create silent wrong unwinds, infinite loops blocked only by bad-frame checks, or cache poisoning across frames.

## Test/Build Signals
High-value tests include stepping through normal and signal frames, cache hits/misses, register-state iteration, AArch64 PAC handling, invalid CFI rejection, and unwinding across FDE boundaries.
