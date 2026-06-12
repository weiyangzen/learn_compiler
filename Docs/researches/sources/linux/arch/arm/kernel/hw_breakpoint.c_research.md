# Research: sources/linux/arch/arm/kernel/hw_breakpoint.c

## Purpose
Implements ARM hardware breakpoint and watchpoint support for the perf/hw_breakpoint framework, including register discovery, monitor-mode setup, exception handling, and power-management restore.

## Important APIs/Data Structures
Major entry points include `arch_install_hw_breakpoint`, `arch_uninstall_hw_breakpoint`, `hw_breakpoint_arch_parse`, `hw_breakpoint_slots`, `arch_get_debug_arch`, `arch_get_max_wp_len`, and `hw_breakpoint_pmu_read`. Central data includes per-CPU `bp_on_reg`/`wp_on_reg` slot arrays, `arch_hw_breakpoint`, `arch_hw_breakpoint_ctrl`, and debug-register accessors `read_wb_reg`/`write_wb_reg`.

## Control Flow
Initialization determines debug architecture, usable BRP/WRP counts, watchpoint length limits, and registers hooks/traps. Parse/build helpers translate generic perf attributes into ARM control register encodings, validate privilege and alignment, and reject unsupported stepping cases. Install/uninstall functions program the debug registers. Exception handlers distinguish breakpoints vs watchpoints, identify the triggering slot, invoke `perf_bp_event()`, and for default handlers install mismatch single-step breakpoints so execution can continue safely.

## Dependencies
Depends on ARM debug coprocessor register access, perf event core, exception/undef trap infrastructure, CPU PM notifiers, and optional CFI/coresight support.

## Integration Points
This file is the architecture backend behind Linux perf breakpoints on ARM. It also integrates with exception handling and CPU power-management restore paths to preserve debug state across low-power transitions.

## Risks
The code is large and hardware-version-sensitive. Misprogrammed debug registers can trap unexpectedly, miss events, or leave monitor mode unusable. Watchpoint attribution is heuristic on older cores and can be imprecise by design.

## Test/Build Signals
Initialization failures report unsupported debug architectures or monitor-mode problems. Runtime signals include successful perf breakpoint/watchpoint events, correct single-step recovery, and preserved state across CPU PM events.
