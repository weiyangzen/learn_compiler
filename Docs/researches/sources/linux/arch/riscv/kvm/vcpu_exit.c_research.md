# Research: sources/linux/arch/riscv/kvm/vcpu_exit.c

## Purpose
Dispatches guest exits after the low-level guest/host switch, handling page faults, virtual instruction traps, SBI ecalls, debug exits, and redirectable traps.

## Important APIs/Data Structures
- `gstage_page_fault()`: resolves guest-stage faults into memory mappings or MMIO exits.
- `kvm_riscv_vcpu_unpriv_read()`: helper to safely read guest instruction/data with trap capture.
- `kvm_riscv_vcpu_trap_redirect()`: injects a trap into the guest by programming VS-level state.
- `kvm_riscv_vcpu_exit()`: top-level exit dispatcher.

## Control Flow
- Interrupt exits are ignored and return directly to the guest run loop.
- Fault/exception dispatch switches on `scause`: redirectable access/misalignment/illegal traps go through `vcpu_redirect()`, virtual instruction faults go to `vcpu_insn.c`, guest page faults either map memory or synthesize MMIO access, supervisor ecalls route to SBI emulation, and breakpoints exit to userspace with `KVM_EXIT_DEBUG`.
- Negative returns trigger detailed error logging.

## Dependencies
- Uses MMU mapping from `mmu.c`, MMIO emulation from `vcpu_insn.c`, and NaCl-aware trap setup from the low-level switch path in `vcpu.c`.

## Integration Points
- Called at the bottom of the VCPU run loop in `vcpu.c`.
- Trap redirection semantics determine whether faults are absorbed in-kernel or reflected back into the guest OS.

## Risks
- Guest-vs-host trap attribution is subtle; incorrect `SPV` handling could redirect host-side issues into the guest or vice versa.
- `kvm_riscv_vcpu_unpriv_read()` temporarily swaps trap vectors and `HSTATUS`, so low-level correctness is critical.

## Test/Build Signals
- Error paths log full trap state.
- Normal behavior is reflected in correct guest fault recovery, MMIO exits, SBI emulation, and guest debug exits.
