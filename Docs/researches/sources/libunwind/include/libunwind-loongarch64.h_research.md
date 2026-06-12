# Research: sources/libunwind/include/libunwind-loongarch64.h

## Purpose
This header defines the LoongArch64 target ABI surface for libunwind. It supplies register numbering, word types, context capture hooks, and target-specific constants needed by generic cursor/unwind logic.

## Important APIs/Data Structures
- Target macros: `UNW_TARGET_LOONGARCH64`, `UNW_TDEP_CURSOR_LEN`, `UNW_TDEP_NUM_EH_REGS`.
- Types: `unw_word_t`, `unw_sword_t`, `unw_tdep_fpreg_t`, `unw_tdep_save_loc_t`, `unw_tdep_context_t`, `unw_tdep_proc_info_t`.
- Register enum `loongarch64_regnum_t` with GPRs, `PC`, `CFA`, and canonical `UNW_TDEP_IP/SP/EH`.
- Helpers: `unw_tdep_getcontext`, `unw_tdep_is_fpreg`.

## Control Flow
- The header maps LoongArch64 machine state into libunwind’s generic expectations.
- `unw_tdep_getcontext` captures the current register context; unwinding then interprets saved locations using the register enum defined here.

## Dependencies
- Integer and `ucontext` headers plus `libunwind-dynamic.h` and `libunwind-common.h`.

## Integration Points
- Installed for LoongArch64 targets through `Makefile.am`.
- Consumed by machine-dependent unwind code and any API users that need stable register IDs.

## Risks
- The file contains several `FIXME` comments around cursor sizing, EH register semantics, and missing “other registers”, so the ABI mapping is still visibly conservative.
- As a newer architecture port, mismatch risk with toolchain or kernel conventions is higher.

## Test/Build Signals
- Signals come from LoongArch64 configure/build success and any cross/native unwind tests that exercise the target.
- Compile-time drift around `ucontext_t` or register conventions would be caught early on target builds.
