# Research: sources/libunwind/include/libunwind-ppc32.h

## Purpose
This header defines the PowerPC 32-bit target ABI for libunwind. It establishes register numbering aligned with `.eh_frame` conventions and provides the target-specific type/context contract used by the generic unwinder.

## Important APIs/Data Structures
- Target macros: `UNW_TARGET_PPC32`, `UNW_TDEP_CURSOR_LEN`, `UNW_TDEP_NUM_EH_REGS`.
- Types: `unw_word_t`, `unw_sword_t`, `unw_tdep_fpreg_t`, `unw_tdep_save_loc_t`, `unw_tdep_context_t`, `unw_tdep_proc_info_t`.
- Register enum `ppc32_regnum_t` covering GPRs, LR, CTR, XER, CCR, and FPRs.
- Context helper macro `unw_tdep_getcontext` and classifier `unw_tdep_is_fpreg`.

## Control Flow
- The header codifies a direct mapping between PowerPC register numbers and unwind column numbers, simplifying the cursor/state logic used elsewhere.
- `unw_tdep_getcontext` wraps `getcontext`, after which unwinding advances through the register IDs defined here.

## Dependencies
- Integer and `ucontext` headers plus `libunwind-dynamic.h` and `libunwind-common.h`.

## Integration Points
- Installed for PPC32 targets when the configure conditionals select it.
- Used by machine-dependent save-location logic and DWARF consumers that need stable register identifiers.

## Risks
- The file documents that the mapping strategy was initially chosen for simplicity, which suggests some ABI corners may rely on convention rather than exhaustive validation.
- `UNW_TDEP_CURSOR_LEN` is an ABI promise to callers and must stay coherent with the hidden cursor struct.

## Test/Build Signals
- Signals come from PPC32-targeted builds and any QEMU/native unwind tests.
- Misalignment between `.eh_frame` expectations and this register map would surface as broken frame stepping.
