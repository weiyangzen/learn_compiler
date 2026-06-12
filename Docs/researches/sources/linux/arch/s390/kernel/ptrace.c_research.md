# Research: sources/linux/arch/s390/kernel/ptrace.c

## Purpose
This file implements the s390 ptrace and user-regset interface. It manages low-level user-area peeks/pokes, PER/single-step control, transactional-execution debug control, guarded-storage and runtime-instrumentation regsets, and register-name lookup for tooling.

## Important APIs/data structures
- `update_cr_regs(struct task_struct *task)`: central control-register/PER programming logic used during context switch and ptrace changes.
- Legacy ptrace accessors: `peek_user()`, `poke_user()`, `arch_ptrace()`.
- Regset getters/setters such as `s390_regs_get/set`, `s390_fpregs_get/set`, `s390_vxrs_*`, `s390_gs_*`, `s390_runtime_instr_*`.
- `s390_regsets[]` and `user_s390_view`: exported regset description for ELF notes and ptrace/regset APIs.
- Register-name helpers `regs_query_register_offset()` and `regs_query_register_name()`.

## Control flow
- `update_cr_regs()` reads current CR0/CR2, derives new transactional-execution and guarded-storage enable bits from thread flags/pointers, loads changed control registers, merges single-step or uprobe stepping into user PER registers, and enables/disables PSW PER mode accordingly.
- Legacy USER-area access is split by field location: PSW/GPRs from `task_pt_regs()`, access registers from `thread.acrs`, FPU state from `thread.ufpu`, and PER metadata from `thread.per_user/per_event`. Pokes validate PSW mask constraints, special-case broken GDB ACR layout behavior, and update syscall metadata if GPR2 changes during a syscall-stop.
- `arch_ptrace()` handles architecture-specific requests including `PTRACE_{PEEK,POKE}USR(_AREA)`, TE enable/disable and randomized abort mode, and last-break retrieval, falling back to generic `ptrace_request()` otherwise.
- Regset getters/setters expose structured access to GPRs, FPRs, vector registers, system-call number, last-break, transaction diagnostic block, guarded-storage control blocks, and runtime-instrumentation control blocks, including validation and on-demand allocation for GS/RI state.
- `is_ri_cb_valid()` enforces tight structural rules before accepting a user-supplied RI control block.

## Dependencies
- Generic ptrace/regset core, seccomp/audit headers, task-stack helpers, and uaccess.
- s390-specific PER, guarded-storage, transactional execution, runtime instrumentation, vector/FPU, and low-level control-register helpers.
- `process.c` calls `update_cr_regs()` during context switch.

## Integration points
- Generic ptrace core routes architecture-specific requests here through `arch_ptrace()`.
- ELF core dumps and regset consumers use `task_user_regset_view()`.
- Debuggers depend on legacy USER-area compatibility quirks preserved here, especially around ACR15 layout and PER fields.

## Risks
- The file preserves multiple historical ABI quirks for debuggers; cleanup that looks harmless can break old GDB behavior.
- PSW validation is security-sensitive and architecture-specific. Loosening those checks would allow invalid address-space or addressing-mode states.
- GS and RI setters allocate and install control blocks with preemption disabled around current-task loads; race mistakes would affect live hardware state.

## Test/build signals
- Build signal: successful registration of `task_user_regset_view()` and ptrace arch hooks.
- Runtime validation includes GPR/FPR/vector regset round-trips, legacy `PTRACE_PEEKUSR/POKEUSR`, PER single-step/block-step behavior, TE control requests, and GS/RI regset updates on current and non-current tasks.
