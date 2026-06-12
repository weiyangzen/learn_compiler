# Research: sources/linux/arch/powerpc/kernel/hw_breakpoint.c

## Purpose
This file implements the PowerPC architecture backend for perf/ptrace hardware data breakpoints. It manages watchpoint slot allocation, architecture-specific breakpoint parsing, debug-register programming, exception dispatch, and single-step recovery semantics.

## Important APIs/data structures
- Per-CPU slot state: `DEFINE_PER_CPU(struct perf_event *, bp_per_reg[HBP_NUM_MAX])`.
- Public hooks: `hw_breakpoint_slots`, `arch_install_hw_breakpoint`, `arch_uninstall_hw_breakpoint`, `arch_bp_generic_fields`, `hw_breakpoint_arch_parse`, `thread_change_pc`, `hw_breakpoint_exceptions_notify`, `flush_ptrace_hw_breakpoint`, `ptrace_triggered`.
- Main exception handlers: `hw_breakpoint_handler`, `single_step_dabr_instruction`.
- Internal helpers: `hw_breakpoint_validate_len`, `stepping_handler`, `handle_p10dd1_spurious_exception`, `handler_error`, `larx_stcx_err`.
- External arch interfaces used heavily: `__set_breakpoint`, `nr_wp_slots`, `wp_check_constraints`, `wp_get_instr_detail`, `perf_bp_event`.

## Control flow
- Installation searches for a free per-CPU watchpoint register slot, records the `perf_event`, and programs the hardware unless the watchpoint must wait for a deferred single-step re-arm.
- Parsing translates generic perf breakpoint attributes into PowerPC-specific read/write/kernel/user/hypervisor flags, validates availability, and normalizes range length/alignment constraints for DABR/DAWR.
- On debug exceptions, `hw_breakpoint_exceptions_notify` dispatches either to `hw_breakpoint_handler` for DABR/DAWR matches or to `single_step_dabr_instruction` for follow-up single-step completion.
- `hw_breakpoint_handler` disables watchpoints, collects candidate per-CPU events, decodes the trapped instruction when supported, checks each event against architectural constraints, handles Power10 DD1 spurious quadword cases, and then either:
  - delivers ptrace one-shot callbacks and leaves them disabled,
  - rejects unsupported `larx/stcx` cases,
  - single-steps user/emulatable instructions to preserve trigger-after-execute semantics, or
  - calls `perf_bp_event` directly when safe.
- After handling, remaining breakpoints are reprogrammed into the hardware.
- `single_step_dabr_instruction` completes deferred callbacks after an MSR_SE single-step and re-arms the affected breakpoints.
- `thread_change_pc` clears stale single-step state when execution context changes would otherwise lose the armed-step semantics.

## Dependencies
- Perf and notifier layers: `linux/hw_breakpoint.h`, `linux/notifier.h`.
- PowerPC debug helpers from `asm/hw_breakpoint.h`, `asm/sstep.h`, `asm/debug.h`, `asm/inst.h`.
- Constraint logic from `hw_breakpoint_constraints.c`.
- External breakpoint programming helpers and CPU feature predicates.

## Integration points
- Serves perf hardware-breakpoint registration and ptrace watchpoint use cases.
- Hooks into die notifier/debug exception delivery via `hw_breakpoint_exceptions_notify`.
- Interacts with task-thread state for ptrace breakpoint cleanup and context changes.
- Depends on C and assembly exception paths to call into the notifier with valid `die_args`.

## Risks
- Single-step emulation and re-arm ordering are subtle; mistakes can cause repeated traps, lost events, or incorrect trigger timing.
- Several branches are CPU-generation specific, especially DAWR sizing and the Power10 DD1 workaround.
- User-vs-kernel emulation split means unsupported instructions or decode failures can disable breakpoints unexpectedly.
- The implementation is per-CPU and slot-based; migration/context assumptions must remain aligned with perf core behavior.

## Test/build signals
- Build gates include `CONFIG_PPC_8xx` and CPU feature checks such as DAWR availability and ARCH_31 support.
- Runtime signals are successful perf watchpoints, ptrace one-shot traps, correct single-step completion, and absence of spurious disablement.
- No explicit tests are present here; validation relies on perf/ptrace breakpoint coverage across several CPU generations.
