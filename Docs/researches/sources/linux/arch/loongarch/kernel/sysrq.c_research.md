# Research: sources/linux/arch/loongarch/kernel/sysrq.c

## Purpose
Adds a LoongArch-specific SysRq action to dump TLB state on the local CPU and the rest of the machine.

## Important APIs/data structures
- `sysrq_handle_tlbdump()` is the action handler for SysRq key `x`.
- `sysrq_tlbdump_single()` prints one CPU’s TLB registers and full TLB contents under a spinlock.
- `sysrq_tlbdump_op` registers the action with the SysRq core.

## Control flow
- Invoking the key dumps the local CPU immediately.
- On SMP builds it then schedules work that uses `smp_call_function()` to trigger the same dump on every other CPU.
- A spinlock serializes output so multi-CPU TLB dumps remain readable.

## Dependencies
- SysRq core, workqueues, SMP IPIs, and LoongArch TLB dump helpers.

## Integration points
- Registers at `arch_initcall()` time as key `x` with help text `"show-tlbs(x)"`.

## Risks
- TLB dumps are inherently heavyweight and can flood logs on large systems.
- The code assumes dump helpers are safe in this debugging context.

## Test/build signals
- Runtime verification is pressing SysRq-`x` and observing per-CPU TLB dumps in order.
