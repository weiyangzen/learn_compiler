# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf4-two-entries-loclist.s

## Purpose
This optimized DWARF v4 fixture tests `.debug_loc` location lists with two entries per tracked parameter. It models two helper functions that update globals, forcing parameter locations to transition from a physical register to a GNU entry-value expression.

## Important APIs/Data Structures
The executable symbols are `_Z8helper31ii`, `_Z7helper3ii`, and global variables `z1`, `d1`, `z`, and `d`. The key debug structures are `.debug_loc` lists `.Ldebug_loc0` and `.Ldebug_loc1`, each with two ranges: one `DW_OP_reg5` location and one `DW_OP_GNU_entry_value` plus `DW_OP_stack_value` expression. The `.debug_info` CU contains variable DIEs for globals, subprogram DIEs, and formal parameter DIEs that reference those location lists through `DW_FORM_sec_offset`.

## Control Flow
Each helper receives two integer arguments, accumulates them into global variables, multiplies the updated values, and returns. Optimized code keeps one parameter live in `%edi` only for an initial range, then describes the original value through entry-value DWARF once `%edi` is clobbered. The two functions repeat the pattern with different globals and distinct location-list offsets.

## Dependencies
The file depends on DWARF v4 `.debug_loc`, GNU entry-value opcode encoding, optimized debug-value comments from LLVM, RIP-relative global accesses, and standard `.debug_abbrev`, `.debug_info`, `.debug_str`, and `.debug_line` sections. It also depends on location-list offsets being relative to the beginning of `.debug_loc`.

## Integration Points
BOLT rewriting must update location-list address ranges when functions move and must preserve expression bytes for `DW_OP_GNU_entry_value`. This fixture is relevant to cross-function or cross-CU loclist handling because both lists are based on `.Lfunc_begin0` while the second function's ranges are offset from that first function base.

## Risks
A common failure mode is rewriting only the first location-list entry and losing the second entry-value range. Another risk is interpreting `.Ldebug_loc1` ranges as local to `_Z7helper3ii` rather than relative to the encoded base labels. Corrupting expression lengths would make formal parameters unreadable even if address ranges are correct.

## Test/Build Signals
Strong signals are successful assembly and `llvm-dwarfdump --debug-loc` showing two entries for each list followed by a null terminator. A BOLT regression should confirm that both `helper31:z_` and `helper3:z_` retain register then entry-value locations after rewriting.
