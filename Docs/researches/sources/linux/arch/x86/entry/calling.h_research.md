# Research: sources/linux/arch/x86/entry/calling.h

## Purpose
This header is the macro toolkit for x86 entry/exit assembly. It defines register-save conventions, CR3 switching helpers for PTI/PCID, speculation mitigations, stack-erasure helpers, and thunk-generation machinery shared by entry assembly sources.

## Important APIs and Data Structures
- Register save/restore macros: `PUSH_REGS`, `CLEAR_REGS`, `PUSH_AND_CLEAR_REGS`, `POP_REGS`.
- CR3/PTI helpers: `SWITCH_TO_KERNEL_CR3`, `SWITCH_TO_USER_CR3`, `SWITCH_TO_USER_CR3_NOSTACK`, `SWITCH_TO_USER_CR3_STACK`, `SAVE_AND_SWITCH_TO_KERNEL_CR3`, `PARANOID_RESTORE_CR3`.
- Mitigation helpers: `IBRS_ENTER`, `IBRS_EXIT`, `FENCE_SWAPGS_USER_ENTRY`, `FENCE_SWAPGS_KERNEL_ENTRY`, `STACKLEAK_ERASE`, `STACKLEAK_ERASE_NOCLOBBER`.
- Per-CPU and thunk helpers: `GET_PERCPU_BASE`, `THUNK`.
- PTI-related constants: `PTI_USER_PGTABLE_BIT`, `PTI_USER_PCID_MASK`, and related masks.

## Control Flow
- On x86_64, the macros define the canonical `pt_regs` save/restore sequence and optional clearing of registers to reduce speculative data exposure.
- PTI helpers use `ALTERNATIVE` patching to emit no-op or active CR3-switch code depending on CPU features.
- Mitigation macros insert conditional IBRS, LFENCE, or stack-leak erasure code only when the relevant configuration and CPU features require it.
- The `THUNK` macro generates callable assembly trampolines that preserve entry invariants while redirecting control to target functions.

## Dependencies
- Numerous architecture headers for unwind hints, CPU features, per-CPU state, MSR definitions, page-table types, and speculation mitigations.
- Build-time configuration for 64-bit versus 32-bit and mitigation feature selection.

## Integration Points
- Included directly by `entry.S` and `entry_32.S`.
- Serves as the contract layer between low-level entry assembly and higher-level mitigation/per-CPU infrastructure.
- Macros here are central to syscall, interrupt, exception, and thunk code generation across x86 entry sources.

## Risks
- Small macro changes can alter stack layout, unwind metadata, or CR3 transition ordering and cause catastrophic failures.
- Extensive `ALTERNATIVE` patching means reasoning about final runtime code requires awareness of CPU feature combinations.
- The file mixes correctness, security, and performance concerns, so local simplifications can have system-wide effects.

## Test/Build Signals
- Build-time signals include successful assembly expansion and objtool/unwind validation.
- Runtime validation requires syscall/interrupt entry tests, PTI/PCID configurations, and mitigation-specific coverage.
- Failures tend to be severe: boot issues, bad returns to userspace, or subtle speculation-hardening regressions.
