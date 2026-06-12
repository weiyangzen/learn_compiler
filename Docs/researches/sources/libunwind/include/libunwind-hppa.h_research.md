# Research: sources/libunwind/include/libunwind-hppa.h

## Purpose
This header defines the HPPA/PA-RISC target ABI for libunwind. It supplies word types, register numbering, floating-point classification, and context/proc-info contracts for HPPA unwinding.

## Important APIs/Data Structures
- Target macros: `UNW_TARGET_HPPA`, `UNW_TDEP_CURSOR_LEN`, `UNW_TDEP_NUM_EH_REGS`.
- Types: `unw_word_t`, `unw_sword_t`, `unw_tdep_fpreg_t`, `unw_tdep_save_loc_t`, `unw_tdep_context_t`, `unw_tdep_proc_info_t`.
- Register enum for HPPA register identifiers and canonical `UNW_TDEP_IP/SP/EH`.
- Helpers: `unw_tdep_is_fpreg`, `unw_tdep_getcontext`.

## Control Flow
- The header maps HPPA machine state into libunwind’s target-independent cursor model.
- `unw_tdep_getcontext` captures a live HPPA context; later frame stepping uses the register numbering defined here.

## Dependencies
- Standard integer and `ucontext` headers plus `libunwind-dynamic.h` and `libunwind-common.h`.

## Integration Points
- Public install header for HPPA builds.
- Feeds DWARF register mapping, ptrace/coredump helpers, and machine-dependent unwind code.

## Risks
- HPPA is a niche target, so compatibility drift is harder to catch.
- ABI assumptions around floating-point or register numbering are likely to be under-tested compared with x86/ARM families.

## Test/Build Signals
- Signals depend on HPPA-targeted build success and whatever architecture-specific unwind coverage exists in downstream CI or packaging.
- Header compileability is a strong early indicator because few runtime tests are likely available.
