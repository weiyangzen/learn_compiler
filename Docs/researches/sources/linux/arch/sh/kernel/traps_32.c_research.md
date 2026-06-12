# Research: sources/linux/arch/sh/kernel/traps_32.c

## Purpose
- Implements the bulk of 32-bit SH trap and fault handling, including unaligned access emulation, address errors, FPU traps, software divide exceptions, and trap-table initialization.

## Important APIs/Data Structures
- Important routines include unaligned-access emulation helpers, `do_address_error()`, arithmetic/FPU trap handlers, `per_cpu_trap_init()`, and `trap_init()`.
- Locally defined functions include Copyright, copy_from_kernel_wrapper, copy_to_kernel_wrapper, handle_unaligned_ins, handle_delayslot, failed.

## Control Flow
- Exception vectors feed decoding helpers that inspect the faulting instruction stream, emulate or classify the fault, attempt fixups, signal userspace when needed, and finally install handlers in `trap_init()`.

## Dependencies
- Includes architecture and kernel interfaces: linux/kernel.h, linux/ptrace.h, linux/hardirq.h, linux/init.h, linux/spinlock.h, linux/kallsyms.h, linux/io.h, linux/bug.h, ....
- Depends on exception-table helpers, nofault accessors, signal delivery, math emulation/FPU restore handlers, and SH vector registration helpers.

## Integration Points
- Connects low-level vector setup to higher-level mm, signal, and math-emulation subsystems.

## Risks
- The instruction decoder and delay-slot handling are fragile; mis-emulation can corrupt registers or deliver the wrong signal.

## Test/Build Signals
- File size is 796 lines, which is a rough signal of maintenance complexity and review surface.
- Build signals include the registered exception vectors; useful runtime coverage would exercise unaligned loads/stores, FPU-disabled paths, divide traps, and user/kernel address errors.
