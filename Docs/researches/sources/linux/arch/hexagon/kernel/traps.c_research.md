# Research: sources/linux/arch/hexagon/kernel/traps.c

## Purpose
This file implements Hexagon synchronous trap and exception handling above the raw entry assembly. It decodes architectural causes, reports register and stack state, turns faults into Linux signals or fatal kernel errors, and handles syscall and debug trap dispatch.

## Important APIs/Data Structures
Key entry points are `show_stack()`, `die()`, `die_if_kernel()`, `do_genex()`, and `do_trap0()`. The file defines cause-class helpers like `ex_name()` and specialized handlers for misaligned instruction/data accesses, illegal instructions, precise bus errors, and cache errors, all driven by `struct pt_regs` and Hexagon VM exception cause codes.

## Control Flow
General exceptions arrive in `do_genex()`, which inspects the encoded cause, routes to the appropriate specific handler, and either signals user mode or terminates the kernel path. Syscall and debug-related trap handling enters through `do_trap0()`, while stack dumping and `die*()` paths provide diagnostics before panic or signal delivery.

## Dependencies
The file depends on scheduler signal/debug headers, kallsyms, kdebug, ptrace, Linux syscall/signal interfaces, and Hexagon trap and VM-fault definitions. It consumes the saved register format from `registers.h` and relies on MM fault helpers in `mm/vm_fault.c`.

## Integration Points
`vm_entry.S` funnels exception entry into these C handlers, `vm_events.c` supplies generic IRQ context around them, and `signal.c` consumes the resulting signal decisions for user mode. Stack walking overlaps with `stacktrace.c` and task-layout assumptions from `process.c`.

## Risks
Trap handlers sit at a high-severity boundary: wrong cause decoding or user/kernel-mode decisions can either kill valid tasks or let kernel faults escape. The file also mixes diagnostic unwinding with recovery logic, so invalid stack-state assumptions can make fault reporting worse instead of better.

## Test/Build Signals
Compile coverage is unconditional. Runtime signals include correct page-fault routing, expected SIGILL/SIGBUS/SIGSEGV behavior for user faults, sane kernel oops output, and stable syscall/debug trap behavior.
