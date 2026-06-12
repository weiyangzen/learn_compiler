# Research: sources/linux/arch/powerpc/kernel/ptrace/ptrace-noadv.c

## Purpose
`ptrace-noadv.c` supplies stepping and hardware-breakpoint behavior for PowerPC targets without advanced debug registers, using MSR single-step bits and the generic hardware-breakpoint layer when available.

## Important APIs/Data Structures
- Stepping helpers: `user_enable_single_step()`, `user_enable_block_step()`, `user_disable_single_step()`.
- Debug capability and compatibility functions: `ppc_gethwdinfo()`, `ptrace_get_debugreg()`, `ptrace_set_debugreg()`.
- Extended breakpoint API: `ppc_set_hwdebug()`, `ppc_del_hwdebug()`.
- Internal helpers `find_empty_ptrace_bp()` and `find_empty_hw_brk()`.
- Uses `thread.hw_brk[]` and optional `thread.ptrace_bps[]`.

## Control Flow
- Single-step helpers edit return MSR `SE/BE` bits and `TIF_SINGLESTEP`.
- `ppc_gethwdinfo()` reports zero instruction breakpoints, data breakpoint count from `nr_wp_slots()` when supported, and feature bits such as range and DAWR support.
- `ptrace_set_debugreg()` implements the legacy one-slot DABR-like ABI, optionally registering or modifying a user hardware breakpoint through `register_user_hw_breakpoint()` / `modify_user_hw_breakpoint()`.
- `ppc_set_hwdebug()` validates the PPC-specific breakpoint request, accepts only data RW triggers with no condition mode, and either installs a perf-backed watchpoint or fills a software `hw_brk` slot.
- `ppc_del_hwdebug()` removes the perf event or clears the stored slot.

## Dependencies
- Depends on `<linux/hw_breakpoint.h>`, optional `CONFIG_HAVE_HW_BREAKPOINT`, and availability helpers such as `ppc_breakpoint_available()`, `dawr_enabled()`, and `nr_wp_slots()`.
- Uses common ptrace ABI types declared through the shared header.

## Integration Points
- Selected by the Makefile when `CONFIG_PPC_ADV_DEBUG_REGS` is not enabled.
- `ptrace.c` uses its exported functions exactly like the advanced backend, so it is a drop-in policy replacement.

## Risks
- The file exposes only one watchpoint through the legacy interface even when the underlying hardware supports multiple slots.
- Perf-backed and non-perf-backed paths must remain behaviorally aligned or user-visible semantics drift by config.
- Address validation against `TASK_SIZE` is critical because this interface programs watchpoints against user addresses.

## Test/Build Signals
- Runtime capability reporting changes with `CONFIG_HAVE_HW_BREAKPOINT` and CPU feature detection.
- Successful builds across perf-enabled and perf-disabled configurations are important because both code paths are compiled conditionally.
