# Research: sources/libunwind/include/libunwind-mips.h

## Purpose
This header defines libunwind’s MIPS target ABI. It captures ABI-sensitive word sizing, register numbering, and context capture behavior for 32-bit and 64-bit MIPS environments.

## Important APIs/Data Structures
- Target macros: `UNW_TARGET_MIPS`, `UNW_TDEP_CURSOR_LEN`, `UNW_TDEP_NUM_EH_REGS`.
- ABI-sensitive types: `unw_word_t` varies by `_MIPS_SIM`, `unw_sword_t`, `unw_tdep_fpreg_t`.
- Enums: `mips_regnum_t` and `mips_abi_t`.
- Types/helpers: `unw_tdep_save_loc_t`, `unw_tdep_context_t`, `unw_tdep_proc_info_t`, `unw_tdep_getcontext`, `unw_tdep_is_fpreg`.

## Control Flow
- The header first normalizes the active MIPS ABI into word-size types.
- Context capture then routes through a libunwind stub `getcontext` implementation rather than a native libc `getcontext`, because the comment notes that standard support is missing on MIPS.
- Generic unwind logic subsequently uses the register IDs and CFA/IP/SP conventions defined here.

## Dependencies
- Integer and `ucontext` headers plus `libunwind-dynamic.h` and `libunwind-common.h`.

## Integration Points
- Public MIPS header installed conditionally by the autotools build.
- Impacts DWARF register mapping, remote register access, and local context initialization.

## Risks
- Several comments acknowledge incomplete assumptions: floating-point ABI details, EH register count, and the stub context-capture sufficiency.
- Word-size variance across O32/N32/N64 makes incorrect type assumptions particularly dangerous.

## Test/Build Signals
- Signals come from MIPS build success and cross-QEMU test coverage in Unix CI.
- Context-capture bugs would likely show up as unwinding failures even if compilation succeeds.
