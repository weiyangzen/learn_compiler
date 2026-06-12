# Research: sources/linux/arch/x86/entry/entry_fred.c

## Purpose
Implements the FRED-specific C-side dispatcher for user, kernel, and KVM entries. It classifies FRED event types and vectors, routes them to existing x86 exception and interrupt handlers, and finalizes the system-vector table used under FRED.

## Important APIs/Data Structures
Important routines are `fred_entry_from_user`, `fred_entry_from_kernel`, `__fred_entry_from_kvm`, `fred_extint`, `fred_hwexc`, `fred_swexc`, `fred_intx`, and `fred_other`. The file owns `sysvec_table`, a `NR_SYSTEM_VECTORS` array of `idtentry_t`, plus `fred_install_sysvec()` and `fred_complete_exception_setup()` for initialization.

## Control Flow
Each visible entrypoint clears `orig_ax` semantics, inspects `regs->fred_ss.type`, and dispatches to the matching helper. `fred_extint` splits external interrupts into normal IRQ vectors versus system vectors, wrapping system vectors in `irqentry_enter/exit`; `fred_hwexc` and `fred_swexc` switch on trap vectors and call the existing handlers; `fred_other` recognizes syscall and SYSENTER-style FRED events and forwards them directly to `do_syscall_64` or `do_fast_syscall_32`.

## Dependencies
Depends on the broader x86 trap and syscall code via handlers like `exc_page_fault`, `fred_exc_nmi`, `fred_exc_debug`, `common_interrupt`, `do_syscall_64`, and `do_fast_syscall_32`. It also relies on FRED-specific `pt_regs` fields such as `fred_ss.type`, `fred_ss.vector`, `fred_ss.l`, and `fred_cs.sl`.

## Integration Points
This file is the policy layer behind the assembly entrypoints in `entry_64_fred.S`. It integrates classic system-vector registration with FRED by populating `system_vectors` and defaulting missing entries to `fred_handle_spurious_interrupt`.

## Risks
The correctness burden is mostly in event classification. Misrouting by event type or vector would send interrupts through exception paths or vice versa, and syscall recognition must remain tightly coupled to FRED’s metadata bits. The error path in `fred_bad_type` is intentionally severe, so misclassification can turn into panics or fatal oopses quickly.

## Test/Build Signals
Build signals are successful compilation with FRED-enabled kernels and initialization ordering that allows `fred_install_sysvec()` before `fred_complete_exception_setup()`. Runtime signals are proper dispatch of page faults, NMIs, syscalls, and system vectors under FRED, with spurious vectors landing in the fallback handler rather than crashing unpredictably.
