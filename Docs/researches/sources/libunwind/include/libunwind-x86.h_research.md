# Research: sources/libunwind/include/libunwind-x86.h

## Purpose
This header defines the 32-bit x86 target ABI for libunwind. It exposes register numbering, target word types, and context helpers for one of the most established libunwind execution paths.

## Important APIs/Data Structures
- Target macros: `UNW_TARGET_X86`, `UNW_TDEP_CURSOR_LEN`, `UNW_TDEP_NUM_EH_REGS`.
- Types: `unw_word_t`, `unw_sword_t`, aligned/union floating-point storage, `unw_tdep_save_loc_t`, `unw_tdep_context_t`, `unw_tdep_proc_info_t`.
- `x86_regnum_t` enum covering GP, FPU, and control registers plus `UNW_TDEP_IP/SP/EH`.
- Helpers: `unw_tdep_getcontext`, `unw_tdep_is_fpreg`.

## Control Flow
- Local state capture occurs through `unw_tdep_getcontext`.
- Generic frame stepping then uses the x86 register-number contract and save-location conventions defined here.
- Exception-handling state is modeled through `UNW_TDEP_NUM_EH_REGS` and canonical EH register selection.

## Dependencies
- `sys/types.h`, integer headers, `ucontext.h`, and `libunwind-dynamic.h`/`libunwind-common.h`.

## Integration Points
- Public installed header for x86 builds.
- Heavily exercised by Unix CI because native tests run on x86 and x86_64 hosts.

## Risks
- x86 has broad runtime coverage, but subtle ABI issues around FPU or signal contexts can still be platform-specific.
- `UNW_TDEP_CURSOR_LEN` remains ABI-coupled to internal cursor layout.

## Test/Build Signals
- Strong signals exist from native CI `make check` runs on x86/x86_64 Linux.
- Broken register mapping here would likely show up quickly in backtrace and exception tests.
