# Research: sources/linux/arch/powerpc/kvm/booke.c

## Purpose
This is the main BookE KVM runtime for PowerPC. It owns guest register state synchronization, pending-exception queuing and delivery, guest entry/exit orchestration, timer/watchdog handling, ioctl plumbing for registers and sregs, debug support, and the generic BookE module initialization that installs exception handlers.

## Important APIs/data structures
- Stats descriptors `kvm_vm_stats_desc` and `kvm_vcpu_stats_desc` publish BookE-specific KVM accounting.
- State-synchronization helpers include `kvmppc_set_msr()`, `kvmppc_vcpu_sync_spe()`, `kvmppc_vcpu_sync_fpu()`, `kvmppc_vcpu_sync_debug()`, and `kvmppc_set_epcr()`.
- Exception-queue helpers such as `kvmppc_core_queue_*`, `kvmppc_core_dequeue_*`, and `kvmppc_booke_queue_irqprio()` maintain the pending bitmap in `vcpu->arch.pending_exceptions`.
- `kvmppc_booke_irqprio_deliver()` is the core interrupt injector, routing a logical priority into SRR/CSRR/DSRR/MCSRR state and guest IVOR control flow.
- Run-loop functions `kvmppc_core_prepare_to_enter()`, `kvmppc_core_check_requests()`, `kvmppc_vcpu_run()`, and `kvmppc_handle_exit()` govern guest entry and all exit handling.
- Timer/watchdog helpers manage `TCR`, `TSR`, decrementer state, and a host timer used to synthesize watchdog exits.
- Userspace interfaces include register/sregs ioctls, one-reg accessors, guest-debug configuration, translation, and memory-slot hooks.

## Control flow
- Module init allocates a dedicated exception page and copies assembly handlers to the host’s current IVOR offsets so guest/host transitions can swap only `IVPR`, not every IVOR.
- vCPU creation initializes default architectural state, IVOR vectors, timing stats, and delegates backend-specific setup through `kvm_ops`.
- Before guest entry, `kvmppc_core_prepare_to_enter()` delivers pending exceptions if permitted, services wait-state semantics (`MSR_WE`), and cooperates with request handling.
- `kvmppc_vcpu_run()` prepares FPU/Altivec/debug host state, then enters guest execution through `__kvmppc_vcpu_run`.
- On exit, `kvmppc_handle_exit()` accounts timing, restarts host-owned interrupts when needed, optionally fetches the faulting instruction, and dispatches by exit number.
- Exit-specific paths either inject guest exceptions, emulate trapped instructions, satisfy MMIO/TLB faults, return explicit exits to userspace, or re-enter the guest.
- Register and sregs ioctls round-trip through `vcpu_load()`/`vcpu_put()` and then update the software-backed architectural state.

## Dependencies
- Depends on the assembly entry/exit path exported by `booke_interrupts.S` or `bookehv_interrupts.S`.
- Uses generic PowerPC KVM helpers for MMU, emulation, timer accounting, and virtualization requests.
- Backend-specific behavior is abstracted through `vcpu->kvm->arch.kvm_ops`, which is supplied by e500 or other BookE variants.
- Compile-time behavior is heavily shaped by `CONFIG_KVM_BOOKE_HV`, `CONFIG_PPC_FPU`, `CONFIG_ALTIVEC`, `CONFIG_SPE`, `CONFIG_KVM_E500V2`, and related options.

## Integration points
- Central integration hub for all listed BookE/e500 files: headers define its contracts, assembly files implement its low-level entry/exit engine, and e500 code supplies sub-architecture-specific hooks.
- Debug register ownership integrates with userspace `KVM_GUESTDBG_*` ioctls.
- TLB and MMU flows delegate into e500-specific logic during DTLB/ITLB misses and translation requests.
- Timer and interrupt delivery state interacts directly with the guest-visible shared register block.

## Risks
- This file mixes many responsibilities, so state-ordering bugs can cross subsystem boundaries: MSR synchronization affects exception delivery, debug ownership affects SPR emulation, and TLB miss paths depend on correct guest/host mode bookkeeping.
- `kvmppc_handle_exit()` is large and configuration-dependent; adding new exit classes risks incorrect resume flags, missed accounting, or broken interaction with the assembly return path.
- PR/HV mode differences are subtle, especially around debug/MSR semantics and syscall handling.
- Several interfaces are intentionally “best effort” or stubs (`get_fpu`, dirty logging hooks), which can hide missing functionality if callers assume stronger guarantees.

## Test/build signals
- Compile coverage across PR/HV, FPU, Altivec, SPE, and e500 variants is important because major paths are under preprocessor control.
- Runtime signals include successful guest entry/exit, correct exception injection priority, correct syscall/debug behavior, stable MMIO/TLB miss recovery, and correct register ioctl round-trips.
- Watchdog/decrementer behavior and guest-debug flows are strong regression detectors because they exercise both timer requests and exit/resume state transitions.
