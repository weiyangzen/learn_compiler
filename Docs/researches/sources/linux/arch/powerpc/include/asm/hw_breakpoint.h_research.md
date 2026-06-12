# Research: sources/linux/arch/powerpc/include/asm/hw_breakpoint.h

## Purpose
Defines Book3S hardware data-breakpoint capabilities and the perf/ptrace-facing breakpoint management hooks. It is the PowerPC breakpoint ABI layer for perf and debug tooling.

## Important APIs/Data Structures
- `struct arch_hw_breakpoint` stores target address, type, logical length, programmed length, flags, and perf single-step state.
- `HW_BRK_TYPE_*`, `HW_BRK_FLAG_DISABLED`, `HW_BREAKPOINT_SIZE`, `DABR_MAX_LEN`, and `DAWR_MAX_LEN` describe hardware capabilities.
- `nr_wp_slots()` reports whether one or two watchpoint slots exist.
- APIs include `wp_check_constraints()`, `wp_get_instr_detail()`, `hw_breakpoint_arch_parse()`, `arch_install_hw_breakpoint()`, `arch_uninstall_hw_breakpoint()`, `hw_breakpoint_handler()`, `thread_change_pc()`, and `set_dawr()`.

## Control Flow
- Perf or ptrace requests are parsed into `arch_hw_breakpoint`.
- Constraint checks and instruction analysis determine whether the requested watchpoint matches what hardware can express.
- Install/uninstall paths program hardware registers, and exception-notify or die handlers route hits back into perf/ptrace.
- `hw_breakpoint_disable()` clears all watchpoint slots by programming null breakpoints.

## Dependencies
- Depends on CPU feature reporting, `pt_regs`, debug SPR helpers, perf types, and optional `CONFIG_PPC_DAWR`.

## Integration Points
- Perf PMU support, ptrace, die notifiers, and low-level debug exception handling all connect here.
- DAWR support is conditionally enabled and can be forced with `dawr_force_enable`.

## Risks
- Debug-register programming is architecture- and privilege-sensitive.
- Constraint mistakes can produce false positives, missed triggers, or recursive debug faults.
- Slot count varies by CPU feature, so assumptions about available resources must stay dynamic.

## Test/Build Signals
- Build coverage is spread across `CONFIG_HAVE_HW_BREAKPOINT` and `CONFIG_PPC_DAWR`.
- Runtime tests should include perf watchpoints, ptrace watchpoints, kernel/user privilege filtering, and single-step interactions.
