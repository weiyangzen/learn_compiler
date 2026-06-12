# Research: sources/linux/arch/loongarch/kernel/ptrace.c

## Purpose
Implements LoongArch ptrace register access, user regset views, SIMD/LBT state exposure, hardware breakpoint/watchpoint management, and single-step support built on hardware breakpoints.

## Important APIs/data structures
- `task_user_regset_view()` returns the architecture regset view used by ptrace, core dumps, and related tooling.
- Regset handlers cover GPRs, FPRs, CPUCFG, LSX, LASX, LBT, and hardware break/watch resources.
- Hardware breakpoint helpers like `ptrace_hbp_create()`, `ptrace_hbp_set_ctrl()`, and `ptrace_hbp_get_resource_info()` manage per-task `thread.hbp_*` perf events.
- `arch_ptrace()`, `user_enable_single_step()`, and `user_disable_single_step()` provide the top-level ptrace hooks.

## Control flow
- General register get/set copies to and from `task_pt_regs()`, including `orig_a0`, `csr_era`, and `csr_badvaddr`.
- FP/SIMD regsets save live hardware state first, then either copy full-width vector state or pad narrower saved state with `0xff` to satisfy ABI width requirements.
- LBT regsets expose four scratch registers, `eflags`, and `ftop`.
- Hardware breakpoint regsets serialize resource info plus address/mask/control tuples and lazily create perf-backed breakpoint objects when userspace writes them.
- Single-step support allocates or retargets an execute breakpoint at the current PC, remembers the stepped PC, and sets `TIF_SINGLESTEP`.

## Dependencies
- Generic ptrace/regset core, perf hardware breakpoints, LoongArch FP/LBT helpers, CPUCFG access, and `pt_regs` layout.
- Trap handling in `traps.c` consumes `TIF_SINGLESTEP` and hardware breakpoint state.

## Integration points
- Serves ptrace, ELF core dumps, and debugger tooling through the same regset view.
- Reuses the perf breakpoint subsystem rather than implementing a separate watchpoint backend.

## Risks
- The regset ABI is externally visible and must preserve layout and padding conventions.
- Lazy breakpoint creation and thread flags must stay synchronized with context-switch load logic or watchpoints may be lost or spuriously active.
- Single-step uses a real execute breakpoint rather than architectural step flags, so the trap-side skip logic is delicate.

## Test/build signals
- Runtime validation includes gdb register reads/writes, hardware watch/breakpoint use, single-step, and correct core dump regsets.
- Build-time coupling is strong to perf breakpoint support and FP/LBT configuration options.
