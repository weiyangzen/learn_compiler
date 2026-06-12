# Research: sources/libunwind/include/libunwind-x86_64.h

## Purpose
This header defines the x86_64 target ABI for libunwind. It provides the register-number contract, context types, and helper declarations used by the generic unwinder on 64-bit x86 systems.

## Important APIs/Data Structures
- Target macros: `UNW_TARGET_X86_64`, `UNW_TDEP_CURSOR_LEN`, `UNW_TDEP_NUM_EH_REGS`.
- Types: `unw_word_t`, `unw_sword_t`, `unw_tdep_fpreg_t`, `unw_tdep_save_loc_t`, `unw_tdep_context_t`, `unw_tdep_proc_info_t`.
- `x86_64_regnum_t` enum with GP/FP/control register IDs and `UNW_TDEP_IP/SP/EH`.
- Helpers: `unw_tdep_getcontext`, `unw_tdep_is_fpreg`.

## Control Flow
- Captured machine state enters through `unw_tdep_getcontext`.
- Cursor stepping and DWARF save-location evaluation then use the register IDs and canonical stack/IP relationships declared here.

## Dependencies
- `sys/types.h`, integer headers, `ucontext.h`, plus `libunwind-dynamic.h` and `libunwind-common.h`.

## Integration Points
- Public header installed for x86_64 targets.
- One of the most important target headers because native Linux CI runs directly on x86_64 and many remote helpers assume familiarity with this ABI.

## Risks
- The comment on EH register count indicates some semantic uncertainty despite the maturity of the target.
- Any change here has wide blast radius because x86_64 is a primary development and test platform.

## Test/Build Signals
- Strongest signals come from native `make check` on x86_64 in Unix CI.
- Failures usually surface as incorrect backtraces, unw_step regressions, or exception-interoperability issues.
