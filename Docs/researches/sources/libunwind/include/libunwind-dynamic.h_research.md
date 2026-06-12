# Research: sources/libunwind/include/libunwind-dynamic.h

## Purpose
This header defines libunwind’s registration format for dynamically generated code. It lets JIT-like producers describe unwind regions and lets local or remote consumers interpret that data through a stable, padding-conscious binary structure.

## Important APIs/Data Structures
- Enums: `unw_dyn_operation_t`, `unw_dyn_info_format_t`.
- Core structures: `unw_dyn_op_t`, `unw_dyn_region_info_t`, `unw_dyn_proc_info_t`, `unw_dyn_table_info_t`, `unw_dyn_remote_table_info_t`, `unw_dyn_info_t`, `unw_dyn_info_list_t`.
- Entry points: `_U_dyn_register`, `_U_dyn_cancel`.
- Construction helpers: `_U_dyn_region_info_size`, `_U_dyn_op_*` macros, `_U_QP_TRUE`.

## Control Flow
- Producers allocate/fill an `unw_dyn_info_t` graph, register it with `_U_dyn_register`, and later remove it with `_U_dyn_cancel`.
- During unwinding, libunwind matches the current IP against registered `start_ip/end_ip` ranges and interprets the selected format and op arrays to reconstruct caller state.
- The header is explicitly designed so remote unwinders can read the same structures from another process without ambiguous padding.

## Dependencies
- Depends on common libunwind scalar types and target-defined `_U_TDEP_QP_TRUE`.
- Used by both local runtime code and remote unwinding internals.

## Integration Points
- Important for JITs or runtime code generators that need libunwind-compatible unwind metadata.
- Referenced by internal dynamic-info discovery in `libunwind_i.h` and by target-specific unwind implementations.

## Risks
- Binary-layout stability is essential because the same structures are consumed across process boundaries.
- The comments explicitly warn against pointers, padding, enums, and floating-point fields in the wrong places; violating those rules would break remote internalization.

## Test/Build Signals
- Signals are mostly runtime: successful unwinding through dynamically generated code and remote readers correctly parsing registered tables.
- Header changes should be treated as ABI-sensitive for any producer that populates these structs directly.
