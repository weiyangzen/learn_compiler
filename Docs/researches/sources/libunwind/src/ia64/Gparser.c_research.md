# Research: sources/libunwind/src/ia64/Gparser.c

## Purpose
- This file is the IA-64 unwind-descriptor parser. It turns static or dynamic unwind information into an `ia64_state_record` that describes where preserved state lives at a particular instruction point.
- It is one of the backend's core interpretation layers, sitting between raw unwind tables and higher-level save-location or stepping logic.

## Important APIs/Data Structures
- Major entry points are `ia64_fetch_proc_info()`, `ia64_create_state_record()`, `ia64_free_state_record()`, and `ia64_make_proc_info()`.
- Important data structures include `ia64_state_record`, `ia64_reg_state`, `ia64_reg_info`, and `ia64_labeled_state`, all allocated through backend mempools.
- The file customizes `unwind_decoder.h` by defining `UNW_DEC_*` macros that map decoded IA-64 unwind opcodes to state-record mutation helpers such as `desc_prologue()`, `desc_reg_sprel()`, `desc_restore_p()`, and `desc_spill_reg_p()`.

## Control Flow
- The parser maintains a stack of register-state snapshots to implement label/copy-state semantics, updates prologue and body state through dozens of descriptor handlers, and computes a `when_target` corresponding to the cursor IP within the current region.
- For static tables it decodes the raw unwind bytecode through `unw_decode()` from `unwind_decoder.h`; for dynamic unwind info it interprets `unw_dyn_op_t` operations in `parse_dynamic()` and can recurse through aliased procedures.
- After state creation it normalizes derived facts such as restored stack-pointer state, synthesizes a return-link save when needed, and sets `UNW_PI_FLAG_IA64_RBS_SWITCH` if the procedure appears to switch the register backing store.

## Dependencies
- The file depends on `unwind_i.h`, the global mempools initialized in `Gglobal.c`, dynamic unwind-info structures, and the generic IA-64 decoder contract in `unwind_decoder.h`.
- It also depends on proc-info acquisition from `ia64_find_proc_info()` and script-cache helpers when `ia64_make_proc_info()` tries the cached fast path first.

## Integration Points
- Stepping, signal-frame recognition, and script generation all rely on the state records built here rather than reparsing raw unwind tables themselves.
- The parser also drives proc-info population by fetching unwind info on demand and handing ownership back to the address-space hooks through `ia64_put_unwind_info()` when temporary data is no longer needed.

## Risks
- This is one of the highest-risk files in the backend because it encodes the IA-64 unwind ABI in hand-maintained descriptor handlers and state-machine logic.
- State-stack copying, label management, and alias recursion mean correctness depends on both semantic accuracy and careful temporary-memory lifetime handling.

## Test/Build Signals
- The main build signal is successful compilation with all decoder macros satisfied and mempool-backed state types available.
- Runtime signals are stronger: correct stepping, accurate save locations, and stable signal-frame classification all depend on this parser producing sensible `ia64_state_record` output.
