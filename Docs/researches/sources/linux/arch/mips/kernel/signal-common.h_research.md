# Research: sources/linux/arch/mips/kernel/signal-common.h

## Purpose
This header collects shared declarations and helper macros used by MIPS signal-delivery code, especially for stack-frame selection and FP/MSA context save/restore.

## Important APIs/data structures
- `get_sigframe()`: chooses the user signal-frame address.
- `fpcsr_pending()`: checks and clears pending FP exceptions in saved user context.
- `lock_fpu_owner()` / `unlock_fpu_owner()`: paired macros that block preemption and page faults while manipulating FP ownership.
- Assembly entry points `_save_fp_context`, `_restore_fp_context`, `_save_msa_all_upper`, `_restore_msa_all_upper`.
- `setup_sigcontext()` and `restore_sigcontext()`: C helpers for the architectural signal context.

## Control flow
This file does not contain runtime control flow itself, but it defines the contract signal-handling C code relies on. Callers select a signal frame with `get_sigframe()`, lock FP ownership around FP context transfer when needed, call the assembly helpers to move FP/MSA state between hardware and user memory, and then use the sigcontext helpers to populate or restore the non-FP architectural state.

## Dependencies
The header depends on signal and ptrace context types defined elsewhere in the MIPS architecture code, plus the assembly implementations exported from the FP support files. The optional debug macro also assumes printk availability.

## Integration points
It is shared infrastructure for MIPS signal-delivery and signal-return code. The assembly functions declared here are implemented in files such as `r4k_fpu.S` and `r2300_fpu.S`.

## Risks
The header itself is simple, but its declarations must match the exact C and assembly calling conventions used by signal code. Drift here would break signal-frame construction or FP/MSA restoration in ways that are hard for user space to diagnose.

## Test/build signals
Build signals include successful linkage between C signal code and the exported assembly symbols. Runtime signals are correct signal delivery and return for tasks using scalar FP or MSA, including proper handling of invalid user frames and pending FP exception state.
