# Research: sources/linux/arch/mips/kernel/r4k_fpu.S

## Purpose
This file implements R4k-style floating-point and MSA context save/restore logic. It supports both kernel thread-state spills and user signal-context transfers, including mixed FP register modes and vector register handling.

## Important APIs/data structures
- Thread-context helpers: `_save_fp`, `_restore_fp`, `_save_msa`, `_restore_msa`, `_init_msa_upper`.
- Signal-context helpers: `_save_fp_context`, `_restore_fp_context`, `_save_msa_all_upper`, `_restore_msa_all_upper`.
- Local macro `EX`: fault-table-wrapped memory access primitive.
- MSA helper macro generators `op_msa_wr` and per-register dispatch stubs.

## Control flow
The basic FP thread helpers use architecture macros to spill or reload the hardware FP state. The signal-context routines first handle FCSR, then save or restore odd registers conditionally when the hardware supports 64-bit FP register mode, and always process the even-register set. User-memory accesses are wrapped in exception-table entries so bad signal frames turn into `-EFAULT`. When MSA is enabled, separate helpers manage full vector state and the upper halves needed for signal ABI support.

## Dependencies
The file depends on MIPS FP/MSA assembly macros, status-register interpretation for FR mode, and exception-table support. Build paths vary substantially with `CONFIG_64BIT`, `CONFIG_CPU_MIPSR2+`, and `CONFIG_CPU_HAS_MSA`.

## Integration points
Its symbols back the FPU context-switch layer, ptrace/regset support, and signal save/restore paths declared in `signal-common.h`. It is the low-level implementation that C code relies on when moving FP/MSA state between hardware and memory.

## Risks
This code has to match several ABI layouts simultaneously: scalar FP, FR-enabled odd-register mode, and vector/MSA state. Any mismatch in offset, mode detection, or fault-table coverage can corrupt user FP context or break signal return.

## Test/build signals
Build signals include successful assembly under multiple FP/MSA configurations. Runtime signals are correct FP/MSA preservation across context switches, working ptrace/core-dump regsets, and successful signal delivery/return for tasks using scalar FP and MSA.
