# Research: sources/linux/arch/arm64/kernel/ptrace.c

## Purpose
- Implements arm64 ptrace, regset, and syscall-stop handling for both native AArch64 and compat AArch32 tasks.
- Exposes a large cross-section of architectural thread state to debuggers and core-dump machinery, including FPSIMD, SVE/SME, PAC, tagged addresses, POE, GCS, hardware breakpoints, and syscall metadata.

## Important APIs/Data Structures
- Register metadata: `regoffset_table`, `regs_query_register_offset()`, `regs_get_kernel_stack_nth()`.
- Breakpoint support: `ptrace_hbptriggered()`, `flush_ptrace_hw_breakpoint()`, and the `ptrace_hbp_*` helpers.
- Regset views: `user_aarch64_view`, `user_aarch32_view`, `user_aarch32_ptrace_view`.
- Syscall tracing: `syscall_trace_enter()`, `syscall_trace_exit()`, `report_syscall_entry()`, `report_syscall_exit()`.
- Register validation: `valid_user_regs()`, `valid_native_regs()`, `valid_compat_regs()`.

## Control Flow
- Regset get/set callbacks synchronize live hardware state into thread storage when needed, then marshal native or compat register layouts to/from userspace.
- Feature-specific regsets each validate support and preserve invariants: SVE/SME manage vector length and state allocation, PAC regsets expose masks and keys, POE/GCS regsets serialize thread fields, and hardware breakpoint regsets create or modify perf-backed breakpoint events.
- Syscall tracing clobbers a scratch GPR temporarily to signal entry vs exit stop direction, invokes ptrace/seccomp/audit/tracepoint hooks, and restores the saved register afterward.
- `valid_user_regs()` sanitizes pstate and single-step state before user-controlled register images are accepted from ptrace or signal paths.

## Dependencies
- Depends on scheduler/task internals, regset core, perf/hw breakpoint infrastructure, cpufeatures, FPSIMD/SVE/SME/MTE/GCS/PAC subsystems, security hooks, audit, seccomp, and tracepoints.
- Shares architectural invariants with `process.c` and `signal.c`.

## Integration Points
- Used by ptrace requests, coredumps, seccomp/tracepoint syscall interception, and compat ptrace emulation.
- Serves as the canonical serialization layer for many arm64-specific thread states.

## Risks
- The file encodes many ABI contracts; layout drift breaks debuggers, checkpoint/restore, or coredumps.
- Scratch-register clobbering during syscall stops is intentionally odd and can surprise tracers.
- Accepting malformed pstate or vector-state writes would be a security and stability issue, so validation paths are central.

## Test/Build Signals
- Extensive config gating (`CONFIG_HAVE_HW_BREAKPOINT`, `CONFIG_ARM64_SVE`, `CONFIG_ARM64_SME`, `CONFIG_ARM64_PTR_AUTH`, `CONFIG_ARM64_GCS`, etc.) means build matrix coverage matters.
- Runtime signals include ptrace errors on unsupported features, perf breakpoint traps, and debugger-visible regset behavior.

