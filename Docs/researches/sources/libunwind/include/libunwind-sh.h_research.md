# Research: sources/libunwind/include/libunwind-sh.h

## Purpose
This header defines the SuperH (`sh`) target ABI for libunwind. It declares the register numbering, target word types, and context contracts required for SH frame unwinding.

## Important APIs/Data Structures
- Target macros: `UNW_TARGET_SH`, `UNW_TDEP_CURSOR_LEN`, `UNW_TDEP_NUM_EH_REGS`.
- Types: `unw_word_t`, `unw_sword_t`, `unw_tdep_fpreg_t`, `unw_tdep_context_t`, `unw_tdep_save_loc_t`, `unw_tdep_proc_info_t`.
- SH register enum and canonical `UNW_TDEP_IP/SP/EH`.
- Helpers: `unw_tdep_getcontext`, `unw_tdep_is_fpreg`.

## Control Flow
- `getcontext` captures the local state, and the generic unwinder then interprets it through the register IDs declared here.
- The header primarily establishes the compile-time mapping layer rather than implementing unwind logic directly.

## Dependencies
- Integer/size/`ucontext` headers plus `libunwind-dynamic.h` and `libunwind-common.h`.

## Integration Points
- Installed only for SH builds.
- Referenced by machine-dependent code and generic cursor logic when targeting SH.

## Risks
- SH is a low-coverage architecture in most modern CI environments, so interface drift is a realistic risk.
- Cursor-size and EH assumptions are comparatively hard to validate without dedicated hardware or emulation coverage.

## Test/Build Signals
- Signals come from SH build success and any cross-target tests configured in the Unix/autotools path.
- Runtime unwind regressions may escape unless explicitly tested.
