# Research: sources/linux/arch/powerpc/kvm/bookehv_interrupts.S

## Purpose
This assembly file implements low-level guest/host transitions for BookE HV-mode KVM, including both 64-bit and 32-bit variants. It handles exception entry from hypervisor-executed guests, captures the richer HV guest context (including MAS registers and guest-readable SPRGs), and returns either to host C code or directly back to the guest.

## Important APIs/data structures
- `kvm_handler_common` factors shared HV exit work such as host stack restoration, PID/MSR handling, optional ESR/DEAR capture, and jump to `kvmppc_resume_host`.
- `kvm_handler` and `kvm_lvl_handler` generate vector handlers for different exception entry conventions on 64-bit and 32-bit builds.
- Flags `NEED_EMU`, `NEED_DEAR`, and `NEED_ESR` indicate which exits need full non-volatile state capture or extra fault registers.
- Exported symbols include many `kvmppc_handler_*_*` vector handlers, `kvmppc_resume_host`, and `__kvmppc_vcpu_run`.
- The file explicitly preserves and restores MAS0-7, guest PID, guest-visible SPRGs, VRSAVE, and selected PACA/normal-save values that matter in HV mode.

## Control flow
- On a guest exception, a generated handler recovers `struct kvm_vcpu`, saves early guest registers and SRR state, then calls `kvm_handler_common`.
- `kvm_handler_common` restores host stack/PID, records guest MSR and PC, forces required host MSR bits for safe exit handling, optionally saves non-volatiles and fault registers, and branches to `kvmppc_resume_host`.
- `kvmppc_resume_host` saves the remaining guest state, including guest SPRGs and MAS registers, restores host MAS state, and calls `kvmppc_handle_exit()`.
- If host C code wants to resume the guest, the assembly path restores guest PID, MAS state, SPRGs, LR/XER/CTR/CR, SRR0/SRR1, and GPRs, then executes `rfi`.
- If host C code wants to exit to userspace, the path restores full host non-volatile register state and returns normally to the caller.

## Dependencies
- Uses PowerPC assembly support headers and KVM offset definitions, plus HV-specific exception-layout headers such as `asm/exception-64e.h` or `head_booke.h`.
- Coupled to the C exit dispatcher in `booke.c`.
- Assumes HV-mode semantics such as guest execution with `MSR_GS`, guest PID virtualization, and MAS-register save/restore around guest entry.

## Integration points
- `booke.c:kvmppc_vcpu_run()` calls `__kvmppc_vcpu_run`.
- `booke.c:kvmppc_handle_exit()` receives the exit number and makes the resume/exit decision consumed by this assembly.
- Debug, MMU, and timer behavior observed by the higher-level BookE code depends on this file saving ESR/DEAR/MAS state correctly for the relevant exceptions.

## Risks
- The file contains dual 64-bit and 32-bit implementations; keeping both in sync with evolving `struct kvm_vcpu` layout and exit semantics is error-prone.
- HV mode preserves more architectural state than PR mode, especially MAS registers and guest SPRGs, so omissions here can surface as extremely subtle guest MMU bugs.
- The comments note a deliberate decision not to use external PID support for instruction fetch recovery, indicating existing constraints and potential blind spots around EPID-related faults.

## Test/build signals
- Build signals include successful assembly in both 32-bit and 64-bit HV configurations.
- Runtime signals include correct guest MMU behavior across exits, correct delivery of doorbell/debug/HV-privileged exceptions, and correct preservation of guest-readable SPRGs and MAS state.
- Any guest corruption after trapped TLB or HV-private events is a strong indicator this file’s save/restore paths regressed.
