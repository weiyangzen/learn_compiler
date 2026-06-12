# Research: sources/linux/arch/xtensa/kernel/hw_breakpoint.c

## Purpose
- Implements Xtensa's architecture-specific perf and ptrace hardware breakpoint/watchpoint backend using IBREAK and DBREAK registers.

## Important APIs/Data Structures
- `hw_breakpoint_slots()`, `arch_check_bp_in_kernelspace()`, `hw_breakpoint_arch_parse()`, `arch_install_hw_breakpoint()`, `arch_uninstall_hw_breakpoint()`, and `check_hw_breakpoint()`.
- Ptrace-support helpers such as `flush_ptrace_hw_breakpoint()`, `clear_ptrace_hw_breakpoint()`, and `restore_dbreak()`.

## Control Flow
- Perf-event attributes are translated into Xtensa breakpoint types, lengths, and alignment constraints before a free per-CPU IBREAK or DBREAK slot is allocated.
- Install and uninstall paths program `IBREAKA`, `IBREAKENABLE`, `DBREAKA`, and `DBREAKC` via the small `xtensa_wsr()` helper and per-CPU slot arrays.
- Task teardown and ptrace paths explicitly unregister or zero child-visible breakpoint ownership so clone and exec do not leak parent debug state.

## Dependencies
- Depends on perf core types, `asm/hw_breakpoint.h`, and register constants from `regs.h`.

## Integration Points
- Bridges generic perf and ptrace breakpoint APIs into Xtensa debug hardware and the debug-exception return path in `entry.S`.

## Risks
- Scarce hardware slots and direct SR programming make this easy to get wrong. Bugs can misattribute breakpoints, leave debug state armed across tasks, or wedge single-step recovery.

## Test/Build Signals
- Build signal is successful perf and ptrace linkage under `CONFIG_HAVE_HW_BREAKPOINT`.
- Runtime signals are correct user and kernel breakpoint hits, clean unregister on task exit, and reliable debug-register restoration after syscalls.
