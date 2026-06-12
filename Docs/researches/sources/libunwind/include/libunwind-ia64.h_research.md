# Research: sources/libunwind/include/libunwind-ia64.h

## Purpose
This is the IA-64-specific libunwind ABI header. It captures IA-64’s unusual register model, register-backing-store behavior, and dedicated unwind-table helpers that differ materially from the DWARF-first model used on most other targets.

## Important APIs/Data Structures
- Target macros: `UNW_TARGET_IA64`, `UNW_TDEP_CURSOR_LEN`, `UNW_PI_FLAG_IA64_RBS_SWITCH`.
- Types: `unw_word_t`, `unw_sword_t`, aligned union `unw_tdep_fpreg_t`, `unw_tdep_save_loc_t`, `unw_tdep_context_t`, `unw_tdep_proc_info_t`.
- Large `ia64_regnum_t` enum covering GR, NaT, FR, AR, BR, predicate, and frame-info registers.
- Helpers: `unw_tdep_getcontext`, `unw_tdep_is_fpreg`, `unw_search_ia64_unwind_table`, `_Uia64_find_dyn_list`, `_Uia64_get_kernel_table`.

## Control Flow
- IA-64 unwinding may use dedicated unwind tables rather than generic DWARF-only logic.
- `unw_search_ia64_unwind_table` resolves procedure info for an IP, `_Uia64_find_dyn_list` locates special dynamic-info entries, and `_Uia64_get_kernel_table` obtains kernel unwind data.
- Save locations include `nat_bitnr`, reflecting IA-64’s NaT state handling during restore.

## Dependencies
- Integer and `ucontext` headers, plus `libunwind-dynamic.h` and `libunwind-common.h`.
- Special handling for HP-UX and Intel compiler quirks is embedded in the header.

## Integration Points
- Central contract for IA-64 machine-dependent unwind code and any caller manipulating IA-64-specific registers.
- Connects to dynamic-info and kernel-table logic that has no equivalent on simpler targets.

## Risks
- IA-64 semantics are substantially more complex than other architectures, especially around RBS switches and NaT preservation.
- Platform-specific exceptions for HP-UX and signal-safety constraints make maintenance fragile.

## Test/Build Signals
- Signals come from successful IA-64-targeted builds and any dedicated unwind-table tests.
- Errors here are more likely to appear as subtle unwind corruption than straightforward compilation failures.
