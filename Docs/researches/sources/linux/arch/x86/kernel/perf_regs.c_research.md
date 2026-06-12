# Research: sources/linux/arch/x86/kernel/perf_regs.c

## Purpose
This file translates x86 `pt_regs` state into the perf sampling register ABI. It validates requested register masks, reads general/XMM registers, and handles the awkward NMI case when user register state is only partially established.

## Important APIs/Data Structures
Main APIs are `perf_reg_value()`, `perf_reg_validate()`, `perf_reg_abi()`, and `perf_get_regs_user()`. `pt_regs_offset[]` maps perf register IDs to `struct pt_regs` offsets. On 64-bit builds, `nmi_user_regs` is a per-CPU scratch copy for NMI-safe user sampling.

## Control Flow
`perf_reg_value()` either reads XMM slots from the enclosing `struct x86_perf_regs` or uses `regs_get_register()` with the precomputed offset table. `perf_reg_validate()` rejects unsupported or reserved bits based on build mode. `perf_get_regs_user()` is straightforward outside NMI, but under NMI on 64-bit it detects whether `task_pt_regs()` is in the middle of setup; if so it reports `ABI_NONE`, otherwise it copies the architecturally reliable subset into per-CPU scratch state.

## Dependencies
It depends on perf event core, `pt_regs` layout, ptrace helpers, user-mode detection, and NMI context tracking.

## Integration Points
Perf PMU drivers and sampling paths call these helpers when users request register capture. The ABI choice has to match what user-space perf tooling expects on 32-bit, 64-bit, and compat tasks.

## Risks
The biggest risk is sampling inconsistent user state during NMI. The file deliberately returns partial or no data in that case rather than fabricate full register sets.

## Test/Build Signals
Build-time behavior changes across `CONFIG_X86_32`/`CONFIG_X86_64`. Runtime signals are successful perf register samples and correct ABI tagging for compat tasks.
