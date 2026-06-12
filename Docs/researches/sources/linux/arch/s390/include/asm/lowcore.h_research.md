# Research: sources/linux/arch/s390/include/asm/lowcore.h

## Purpose
Defines the s390 lowcore layout, the per-CPU privileged memory area used for interrupt state, stacks, current task pointers, timing/accounting fields, and many other machine-critical values.

## Important APIs/data structures
The central type is `struct lowcore`, backed by smaller types like `struct pgm_tdb`. Key helpers are `get_lowcore()`, `set_prefix()`, the external `lowcore_ptr[]`, and assembler macros `GET_LC` and `STMG_LC`.

## Control flow
At runtime, almost every interrupt, context-switch, and low-level MMU path reads or writes lowcore. `get_lowcore()` selects either address 0 or `LOWCORE_ALT_ADDRESS` through the alternatives framework based on `MFEATURE_LOWCORE`; `set_prefix()` programs the hardware prefix register to switch lowcore location.

## Dependencies
Depends on machine-feature detection, control-register and ptrace structures, CPU definitions, and the alternatives framework. The structure embeds many other architectural records such as PSWs, interrupt codes, save areas, timer/accounting fields, and kernel/user ASCEs.

## Integration points
This is one of the most integrated headers in the s390 architecture: IRQ code, scheduler state, KMSAN lowcore handling, percpu addressing, prefix switching, IPL info export, machine checks, and user/kernel address-space switching all depend on it.

## Risks
`struct lowcore` is effectively hardware ABI plus arch-internal ABI. Offsets are heavily constrained and some comments explicitly forbid movement in fixed subranges. Any layout drift can break interrupt entry, dump tools, prefix relocation, or per-CPU state access catastrophically.

## Test/build signals
Signals are broad system boot and interrupt stability, correct lowcore relocation on machines with alternate lowcore support, and successful crash dump tooling that reads fixed lowcore fields. There is no narrow unit test that can substitute for system-level validation.
