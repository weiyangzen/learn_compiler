# Research: sources/libunwind/include/libunwind-s390x.h

## Purpose
This header defines the s390x target ABI for libunwind. It provides word/floating-point types, register numbering, and target helper declarations needed by the generic unwind engine.

## Important APIs/Data Structures
- Target macros: `UNW_TARGET_S390X`, `UNW_TDEP_CURSOR_LEN`, `UNW_TDEP_NUM_EH_REGS`.
- Types: `unw_word_t`, `unw_sword_t`, `unw_tdep_fpreg_t`, `unw_tdep_save_loc_t`, `unw_tdep_context_t`, `unw_tdep_proc_info_t`.
- Register enum for s390x architectural state plus `UNW_TDEP_IP/SP/EH`.
- Helpers: `unw_tdep_getcontext`, `unw_tdep_is_fpreg`.

## Control Flow
- The header translates s390x machine state into libunwind’s generic abstractions through a fixed register-number contract and context capture hook.
- Later unwind steps use these definitions to interpret saved state and frame metadata.

## Dependencies
- `sys/types.h`, integer and `ucontext` headers, and libunwind common/dynamic headers.

## Integration Points
- Public architecture header installed for s390x builds.
- Important for target-specific register access in local, ptrace, or core-based unwinding.

## Risks
- The `UNW_TDEP_NUM_EH_REGS` comment explicitly signals uncertainty, which suggests some exception-handling ABI assumptions are not fully validated.
- Niche-platform maintenance risk is higher than for mainstream architectures.

## Test/Build Signals
- Signals come from s390x-targeted build success and cross-QEMU CI coverage.
- Runtime regressions would likely surface in exception/backtrace tests rather than basic compilation.
