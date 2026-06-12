# Research: sources/linux/arch/powerpc/kernel/dexcr.c

## Purpose
Implements task- and prctl-facing management of the POWER10+ DEXCR execution control register, including boot initialization of the current task's on-exec template.

## Important APIs/data structures
- `init_task_dexcr()`: `early_initcall` that seeds `current->thread.dexcr_onexec`.
- `prctl_to_aspect()`: maps `PR_PPC_DEXCR_*` selectors to specific DEXCR aspect bits.
- `get_dexcr_prctl()` and `set_dexcr_prctl()`: query and modify live and on-exec DEXCR state.
- Uses `task->thread.dexcr_onexec` and DEXCR control flags such as `PR_PPC_DEXCR_CTRL_SET_ONEXEC`.

## Control flow
- Early init exits unless `CPU_FTR_ARCH_31` is present; otherwise it snapshots `SPRN_DEXCR` for the initial task.
- `get_dexcr_prctl()` reports whether an aspect is editable, currently set in hardware, and set in the task's on-exec state.
- `set_dexcr_prctl()` validates the selector, editability, mutually exclusive control flags, and an extra privilege rule for clearing `NPHIE` on exec, then updates both the live SPR and per-task template.

## Dependencies
- Depends on CPU feature checks, PowerPC processor/register headers, task structures, prctl definitions, and Linux capability checks.

## Integration points
- Called by the PowerPC prctl syscall implementation and exec-state handling via `thread.dexcr_onexec`.
- Tied to the architecture feature bit `CPU_FTR_ARCH_31`.

## Risks
- The privilege rule around `DEXCR_PR_NPHIE` protects setuid-style semantics; weakening it would create a security issue.
- This file writes the live DEXCR directly, so incorrect selector mapping affects immediate execution behavior.

## Test/build signals
- Build signal is successful compilation on kernels with prctl and PowerPC ARCH_3.1 support.
- Runtime signals include correct `prctl()` reporting, enforcement of `-EPERM/-EINVAL` cases, and correct persistence of on-exec DEXCR state.
