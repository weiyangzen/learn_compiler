# Research: sources/libunwind/include/libunwind-riscv.h

## Purpose
This header defines the RISC-V target ABI for libunwind. It covers 32-bit and 64-bit word sizing, floating-point width differences, register numbering, and context helpers used by generic unwinding code.

## Important APIs/Data Structures
- Target macros: `UNW_TARGET_RISCV`, `UNW_TDEP_CURSOR_LEN`, `UNW_TDEP_NUM_EH_REGS`.
- ABI-sensitive types: `unw_word_t`, `unw_sword_t`, `unw_tdep_fpreg_t`.
- Register enum for integer and floating-point registers plus canonical `UNW_TDEP_IP/SP/EH`.
- Types/helpers: `unw_tdep_save_loc_t`, `unw_tdep_context_t`, `unw_tdep_proc_info_t`, `unw_tdep_getcontext`, `unw_tdep_is_fpreg`.

## Control Flow
- The header specializes type selection based on XLEN/FP width assumptions.
- Context capture and register numbering then feed the normal cursor/unwind path.
- The canonical CFA/SP/IP selections define how machine-independent code interprets frame state on RISC-V.

## Dependencies
- `sys/types.h`, integer headers, `ucontext.h`, plus `libunwind-dynamic.h` and `libunwind-common.h`.

## Integration Points
- Installed for RISC-V targets via `Makefile.am`.
- Used by DWARF mapping and by any local/remote code that needs stable target register identities.

## Risks
- Mixed 32/64-bit support plus floating-point width variance raises the chance of silent type mismatches.
- As with other newer ports, runtime validation breadth may lag behind the declared API surface.

## Test/Build Signals
- Signals come from RISC-V build success and cross-QEMU Unix CI coverage.
- Mis-specified register roles typically show up during runtime unwind tests rather than compile time.
