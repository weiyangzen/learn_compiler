# Research: sources/linux/arch/mips/kernel/sysrq.c

## Purpose
- Registers a MIPS-specific SysRq command that dumps TLB state.
- Serializes per-CPU TLB dump output and fans the request out to other CPUs on SMP systems.

## Important APIs/Data Structures
- `show_lock` is a spinlock used to keep multi-CPU console output readable.
- `sysrq_tlbdump_single()` prints local CPU ID, TLB registers, and all TLB entries.
- `sysrq_tlbdump_othercpus()` and `sysrq_tlbdump` workqueue support cross-CPU dumping on SMP.
- `sysrq_tlbdump_op` registers key `'x'` with SysRq.

## Control Flow
- Pressing SysRq `x` calls `sysrq_handle_tlbdump()`, which dumps the current CPU synchronously and schedules asynchronous dumping on other CPUs if SMP is enabled.
- The work item invokes `smp_call_function()` so each remote CPU runs `sysrq_tlbdump_single()`.

## Dependencies
- Depends on SysRq registration, SMP helpers, workqueues, TLB debug helpers, and CPU feature headers.

## Integration Points
- Integrates into the global SysRq key namespace at `arch_initcall` time.
- Uses architecture TLB debug support as its payload.

## Risks
- Dumping all TLBs can generate large console output and may be disruptive on large systems.
- The asynchronous remote dump means output ordering across CPUs depends on workqueue scheduling after the local dump.

## Test/Build Signals
- `arch_initcall(mips_sysrq_init)` and `register_sysrq_key('x', ...)` are the build/runtime registration signals.
- Runtime validation is the presence of the `show-tlbs(x)` help text and correct per-CPU dump output when triggered.
