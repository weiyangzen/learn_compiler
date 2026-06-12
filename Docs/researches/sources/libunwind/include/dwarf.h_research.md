# Research: sources/libunwind/include/dwarf.h

## Purpose
This is libunwind’s main internal DWARF model. It defines opcodes, pointer encodings, unwind-state structures, caches, and the machine-independent entry points used to locate and evaluate DWARF call-frame information.

## Important APIs/Data Structures
- Enumerations for DWARF expression ops, CFA opcodes, and register location categories.
- Core state structures: `dwarf_reg_only_state_t`, `dwarf_reg_state_t`, `dwarf_stackable_reg_state_t`, `dwarf_reg_cache_entry_t`, `dwarf_cie_info_t`, `dwarf_state_record_t`, `dwarf_cursor_t`, `dwarf_rs_cache`, `unw_debug_frame_list`.
- Public internal entry points such as `dwarf_find_proc_info`, `dwarf_search_unwind_table`, `dwarf_extract_proc_info_from_fde`, `dwarf_apply_reg_state`, `dwarf_step`, and `dwarf_flush_rs_cache`.
- External pools: `dwarf_reg_state_pool`, `dwarf_cie_info_pool`.

## Control Flow
- The intended flow is: initialize DWARF support, search/load unwind tables, extract CIE/FDE procedure info, evaluate save locations and encoded pointers, then step the cursor frame-by-frame.
- The register-state cache (`dwarf_rs_cache`) memoizes decoded states keyed by instruction boundaries to reduce repeated parsing.
- `dwarf_cursor_t` carries the current unwind context, source procedure info, CFA state, and cache references across that process.

## Dependencies
- Includes `<libunwind.h>`, `<stdatomic.h>`, optional `dl_iterate_phdr` declarations, pthread locking, and target-specific `dwarf-config.h`.
- Depends on `mempool` infrastructure and machine-dependent register numbering/macros from generated/tdep headers.

## Integration Points
- Central integration surface between ELF/DWARF metadata, architecture-specific register maps, and libunwind’s cursor-based API.
- Internal machine-dependent code aliases functions through `UNW_OBJ`/`UNW_ARCH_OBJ`.

## Risks
- Data structure complexity is high, especially around cached register states, stackable state records, and debug-frame lists.
- Bugs here tend to manifest as incorrect backtraces, bad CFA reconstruction, or hard-to-reproduce crashes while unwinding corrupted or remote state.
- Concurrency matters because caches and debug-frame lists use synchronization.

## Test/Build Signals
- Main signals are DWARF-based backtrace/unwind tests, especially across optimized code and shared-library boundaries.
- Compile-time signals include successful generation of target-specific `dwarf-config.h`-driven constants and symbols.
