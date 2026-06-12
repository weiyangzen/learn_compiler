# Research: sources/libunwind/include/libunwind-ppc64.h

## Purpose
This header defines the PowerPC 64-bit libunwind target ABI. It extends the PPC32 model with 64-bit word sizing and additional vector/condition-register coverage needed on PPC64 systems.

## Important APIs/Data Structures
- Target macros: `UNW_TARGET_PPC64`, `UNW_TDEP_CURSOR_LEN`, `UNW_TDEP_NUM_EH_REGS`.
- Types: `unw_word_t`, `unw_sword_t`, `unw_tdep_fpreg_t`, `unw_tdep_vreg_t`, `unw_tdep_save_loc_t`, `unw_tdep_context_t`, `unw_tdep_proc_info_t`.
- Register enum `ppc64_regnum_t` covering GPRs, FPRs, LR/CTR, condition registers, vector registers, and vector status/control fields.
- Helpers: `unw_tdep_getcontext`, `unw_tdep_is_fpreg`.

## Control Flow
- Like PPC32, the header makes generic unwinding possible by assigning stable numeric IDs matching unwind metadata expectations.
- Context capture uses `getcontext`, after which the rest of frame reconstruction is driven by the register enum and target constants.

## Dependencies
- Integer and `ucontext` headers plus `libunwind-dynamic.h` and `libunwind-common.h`.

## Integration Points
- Public target header selected by build conditionals for PPC64.
- Important for any PPC64 unwind implementation dealing with vector-state save/restore semantics.

## Risks
- The register space is broad, including vector and condition machinery that is not uniformly represented in all unwind metadata.
- The comments explicitly note missing FPSCR unwind exposure, which is a correctness limitation callers need to tolerate.

## Test/Build Signals
- Signals come from PPC64 build success and cross/native tests in CI where available.
- Vector-register or condition-register mismatches would likely appear only in deeper runtime unwind tests.
