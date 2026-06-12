# Research: sources/linux/arch/x86/kernel/fpu/regset.c

## Purpose
This file implements the ptrace/core-dump regset interface for x86 FPU state. It exports legacy i387, FXSR, XSAVE, and CET shadow-stack register views, synchronizes live hardware state before reads, and invalidates cached ownership before writes.

## Important APIs/data structures
- Activity predicates `regset_fpregs_active()`, `regset_xregset_fpregs_active()`, and `ssp_active()`.
- Synchronization helpers `sync_fpstate()` and `fpu_force_restore()`.
- Get/set pairs `xfpregs_get/set()`, `xstateregs_get/set()`, `fpregs_get/set()`, and optional `ssp_get/set()`.
- Legacy conversion helpers `convert_from_fxsr()` and `convert_to_fxsr()` plus tag-word translators.

## Control flow
- Read paths synchronize the current task's fpstate from hardware only if the target is current; stopped tasks are assumed already saved.
- FXSR and XSAVE getters serialize either raw fxsave/xsave layout or translate through `copy_xstate_to_uabi_buf()`.
- Setters reject partial writes, sanitize MXCSR and feature masks, invalidate cached hardware ownership, and copy the incoming representation into the task's fpstate.
- The legacy i387 path translates between the old user ABI and internal fxsave layout, including tag-word and instruction-pointer-field differences across 32-bit and 64-bit.
- Optional CET shadow-stack regset support validates alignment and userspace range before updating the saved SSP field.

## Dependencies
- FPU public API, signal/regset helpers, xstate helpers, prctl/CET definitions, vmalloc for staging user XSAVE buffers, and local FPU headers.

## Integration points
- Serves ptrace, core dumps, and any generic regset consumer on x86.
- Shares the uABI translation codepaths with signal handling and xstate copy helpers.
- Updates `thread.pkru` when full xstate writes include PKRU state.

## Risks
- Regset writes must force a later hardware reload or modifications will be silently lost when a task resumes.
- The legacy ABI conversion code is subtle and still required for compat paths and old debuggers.
- Partial or malformed XSAVE buffers are intentionally rejected because accepting them would create ambiguous state.

## Test/build signals
- High-value tests include ptrace get/set across native and compat tasks, core-dump extraction, CET shadow-stack access, and MXCSR/xfeature validation failures.
- Runtime correctness is strongly coupled to the FPU ownership model implemented in `core.c`.
