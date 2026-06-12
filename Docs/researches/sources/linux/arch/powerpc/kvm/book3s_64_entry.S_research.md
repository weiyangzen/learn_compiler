# Research: sources/linux/arch/powerpc/kvm/book3s_64_entry.S

## Purpose
This file contains 64-bit Book3S KVM entry and exit assembly, including interrupt normalization, hypercall interception, POWER9 guest entry, and the corresponding exit path that saves guest state back into the `struct kvm_vcpu`.

## Important APIs/data structures
Key symbols are `kvmppc_hcall`, `kvmppc_interrupt`, and `_GLOBAL(kvmppc_p9_enter_guest)`. The file uses PACA exception save areas, `HSTATE_*` scratch/state fields, and `VCPU_*` offsets for guest GPRs, CR, LR, XER, PC, and MSR. It also conditionally branches to PR or HV handlers and to Ultravisor return paths.

## Control flow
`kvmppc_hcall` normalizes syscall/hcall entry into the common interrupt-save format and then falls into `kvmppc_interrupt`. `kvmppc_interrupt` captures guest state from PACA save areas, handles the special `KVM_GUEST_MODE_SKIP` fault-skipping path, then dispatches to PR or HV interrupt handlers. `kvmppc_p9_enter_guest` saves host nonvolatile state, loads guest registers and SPRs, checks for secure-guest ultravisor return, and finally executes `HRFI_TO_GUEST`. The POWER9 exit labels recover the host stack, save guest state into `struct kvm_vcpu`, restore host nonvolatile registers, flush the link stack, and return to C.

## Dependencies
The file depends on a large set of architecture offsets and macros from `asm-offsets.h`, `exception-64s.h`, `kvm_asm.h`, `kvm_book3s_asm.h`, and `ultravisor-api.h`. It is also tightly coupled to `book3s.c` and the PR/HV exit handlers selected later in the path.

## Integration points
This is the handoff layer between hardware traps and higher-level KVM C code. The common interrupt labels are branched to from generic exception handlers, the POWER9 guest entry symbol is called by HV run code, and the saved `VCPU_*` fields are consumed by common ioctl and emulation code after exits.

## Risks
This is among the most fragile code in the subsystem. It must preserve exact register conventions across real-mode and hypervisor transitions, keep PACA and host-stack pointers valid, and distinguish ordinary exits from skip-mode faults and secure-guest ultravisor returns. Any offset drift between assembly constants and `struct kvm_vcpu` layout would corrupt guest state.

## Test/build signals
Signals include successful assembly for 64-bit Book3S handler builds and runtime verification of guest entry/exit, interrupt reflection, hypercall exits, skip-mode MMIO fallback, and secure-guest return behavior on POWER9-class hardware. The exported `kvmppc_p9_enter_guest` symbol is also a build contract used by C code.
