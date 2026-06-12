# Research: sources/libunwind/include/libunwind-tilegx.h

## Purpose
This header defines the TILE-Gx target ABI for libunwind. It provides the register numbering and target-specific type/context surface necessary for unwinding on TILE-Gx systems.

## Important APIs/Data Structures
- Target macros: `UNW_TARGET_TILEGX`, `UNW_TDEP_CURSOR_LEN`, `UNW_TDEP_NUM_EH_REGS`.
- Types: `unw_word_t`, `unw_sword_t`, `unw_tdep_fpreg_t`, `unw_tdep_save_loc_t`, `unw_tdep_context_t`, `unw_tdep_proc_info_t`.
- TILE-Gx register enums and canonical `UNW_TDEP_IP/SP/EH`.
- Helpers: `unw_tdep_getcontext`, `unw_tdep_is_fpreg`.

## Control Flow
- The header binds TILE-Gx machine state into libunwind’s generic frame model.
- `getcontext` capture initializes the starting state; downstream unwind logic uses the enum-defined register IDs.

## Dependencies
- Integer and `ucontext` headers plus `libunwind-dynamic.h` and `libunwind-common.h`.

## Integration Points
- Installed for TILE-Gx builds through the automake conditionals.
- Supports both generic DWARF-driven unwinding and any target-specific register access layers.

## Risks
- The file contains `FIXME` notes on EH register count, indicating unresolved ABI confidence.
- TILE-Gx is effectively legacy/niche, so regression detection is likely limited.

## Test/Build Signals
- Signals come from TILE-Gx-targeted build success and any emulator-based tests that still exist in downstream environments.
- Basic compileability is a meaningful signal because runtime coverage is likely sparse.
