# Research: sources/libunwind/include/libunwind-arm.h

## Purpose
This header defines the ARM target ABI surface for libunwind. It describes ARM register numbering across core, VFP, FPA, iWMMXt, and mode-specific registers and provides the ARM-specific unwind context capture contract.

## Important APIs/Data Structures
- Target macros: `UNW_TARGET_ARM`, `UNW_TDEP_CURSOR_LEN`, `UNW_TDEP_NUM_EH_REGS`.
- Core types: `unw_word_t`, `unw_sword_t`, `unw_tdep_fpreg_t`, `unw_tdep_save_loc_t`, `unw_tdep_context`.
- Large `arm_regnum_t` enum spanning GP registers, VFP `S`/`D` banks, FPA, iWMMXt, SPSR variants, and banked mode registers.
- Context capture macro `unw_tdep_getcontext` with inline assembly support and `VSTMIA` handling.
- Dispatch helper `unw_tdep_is_fpreg`.

## Control Flow
- The header establishes how local state is captured into an ARM unwind context, then how machine-independent code refers to saved registers by stable numeric IDs.
- Because some ARM targets do not expose a suitable `ucontext_t`, the file defines its own `unw_tdep_context` and capture sequence instead of aliasing the system type.

## Dependencies
- Integer/size headers, dynamic/common libunwind headers, and compiler support for the inline assembly used in context capture.

## Integration Points
- Selected as the public ARM header by the autotools build.
- Its register layout drives DWARF mapping, ptrace/coredump register access, and higher-level cursor logic on ARM.

## Risks
- ARM register-space complexity is high, especially with legacy floating-point and banked-register numbering.
- The file contains explicit “FIXME” notes on cursor size and EH register count, indicating areas where ABI assumptions may be incomplete.
- Inline assembly capture paths can be toolchain-sensitive.

## Test/Build Signals
- Signals come from ARM build success and ARM/native or QEMU-backed unwind tests.
- Mis-specified registers or context fields usually appear as broken frame stepping rather than simple compile errors.
