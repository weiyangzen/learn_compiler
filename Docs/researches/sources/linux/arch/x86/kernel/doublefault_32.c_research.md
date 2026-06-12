# Research: sources/linux/arch/x86/kernel/doublefault_32.c

## Purpose
This file implements the 32-bit x86 double-fault recovery shim and per-CPU double-fault TSS setup. It constructs a synthetic `pt_regs` frame from the double-fault task state and hands control to the common exception handler.

## Important APIs/data structures
- `struct doublefault_stack` per-CPU storage with a dedicated TSS and stack.
- `doublefault_shim()`: non-returning C-side handler entered after the assembly double-fault stub.
- `set_df_gdt_entry()`: installs the double-fault TSS descriptor in the GDT.
- `doublefault_init_cpu_tss()`: initializes the per-CPU TSS stack pointer and descriptor.

## Control flow
- The CPU enters the double-fault task with CR0.TS and NT already cleared.
- `doublefault_shim()` snapshots CR2, reloads the normal task register, reinstalls the TSS descriptor, marks IRQs off, reconstructs `struct pt_regs` fields from the hardware TSS, and calls `exc_double_fault()`.
- It then panics unconditionally because 32-bit task switches do not preserve enough state to safely return, especially CR3 under PTI.
- CPU bring-up calls `doublefault_init_cpu_tss()` to wire each CPU's dedicated double-fault stack into the GDT.

## Dependencies
- 32-bit task-state and descriptor helpers from `asm/desc.h`, `asm/doublefault.h`, and `asm/traps.h`.
- CPU entry-area accessors for locating the per-CPU stack.

## Integration points
- Supplies the stack/TSS state used by the assembly double-fault entry path.
- Bridges hardware task-switch state into the common x86 exception reporting path.

## Risks
- Double-fault handling is last-resort code; any bug here usually becomes a triple fault or an unusable diagnostic path.
- The unwinder cannot see the synthetic `pt_regs` frame construction in C, which limits nested-stack diagnostics.

## Test/build signals
- Relevant only on 32-bit x86 with double-fault support.
- Validation is mostly indirect: successful diagnostic output instead of a reset on intentionally provoked double faults.
