# Research: sources/linux/arch/powerpc/kvm/book3s_hv_rmhandlers.S

## Purpose
This assembly file is the real-mode entry/exit and interrupt-handling backbone for Book3S HV guests on pre-POWER9/P7-P8 style paths. It switches between host and guest partitions, coordinates multi-threaded core entry/exit, handles real-mode hypercalls and interrupts, manages cede/nap behavior, preserves FP/VMX/VSX/TM/PMU state, and routes severe host-side failures into a dedicated bad-interrupt path.

## Important APIs/Data Structures
- `kvmppc_hv_entry_trampoline` and `kvmppc_call_hv_entry`: real-mode trampoline into `kvmppc_hv_entry`.
- `idle_kvm_start_guest`, `kvmppc_got_guest`, `fast_guest_return`, `kvmhv_switch_to_host`: the main guest entry/return choreography.
- `kvmppc_interrupt_hv`: first-level guest exit handler for interrupts/exceptions arriving while in guest context.
- Fault-specific handlers: `kvmppc_hdsi`, `kvmppc_hisi`, `kvmppc_guest_external`, `machine_check_realmode`, `hmi_realmode`.
- Hypercall path: `hcall_try_real_mode` plus `hcall_real_table`.
- Cede/nap path: `kvmppc_h_cede`, `kvm_do_nap`, `kvm_end_cede`, `kvmppc_check_wake_reason`.
- TM/FP/PMU helpers exported or locally defined here: `kvmppc_save_tm_hv`, `kvmppc_restore_tm_hv`, `kvmppc_save_fp`, `kvmppc_load_fp`, `kvmhv_load_guest_pmu`, `kvmhv_load_host_pmu`, `kvmhv_save_guest_pmu`.
- Core state is carried through PACA `kvm_hstate`, `struct kvmppc_vcore`, and `struct kvm_vcpu` save areas referenced via fixed offsets.

## Control Flow
- Entry starts in `kvmppc_hv_entry_trampoline`, which disables RI and MMU bits as needed and `rfid`s into the real-mode body.
- The primary thread performs the host-to-guest partition switch, applies TB offset, programs shared registers such as PCR/DPDES/VTB, signals secondary threads through `VCORE_IN_GUEST`, and loads guest architectural state.
- `fast_guest_return` writes HSRR0/1, marks guest mode in PACA, optionally updates timing, restores guest GPRs/CR/LR/PPR/CFAR, and `hrfid`s into the guest.
- On interrupt/exception, `kvmppc_interrupt_hv` saves guest state, restores host stack/TOC, makes the state recoverable again, and dispatches based on trap type.
- HDSI/HISI are classified through `kvmppc_hpte_hv_fault()`: retry guest, emulate MMIO, forward as guest DSI/ISI, or exit to host virtual mode.
- `hcall_try_real_mode` handles a whitelist of hypercalls directly in real mode via `hcall_real_table`; `H_TOO_HARD` or disabled calls fall through to host virtual mode.
- `kvmhv_switch_to_host` coordinates all threads during guest exit, restores host partition MMU/TB/PCR state, clears `in_guest`, rearms timers, and returns the trap code.
- The cede path saves non-volatile state, possibly TM/FP, enters nap with PECE bits configured, decodes wake reasons, and either reenters the guest or exits upward.
- Severe exceptions taken while executing host real-mode code in guest MMU context go to `kvmppc_bad_host_intr`, which switches to the emergency stack and parks after saving as much diagnostic state as possible.

## Dependencies
- PowerPC low-level exception/feature-fixup macros, PACA layout, and KVM offset definitions.
- C helpers in neighboring files for MMU faults, TM save/restore, PMU handling, interrupt classification, machine-check/HMI handling, and timing accumulation.
- CPU feature sections (`CPU_FTR_ARCH_207S`, `CPU_FTR_ARCH_300`, `CPU_FTR_TM`, `CPU_FTR_P9_TM_HV_ASSIST`, `CPU_FTR_ALTIVEC`, `CPU_FTR_VSX`) heavily specialize the executed path.

## Integration Points
- This file is tightly coupled to `book3s_hv_rm_mmu.c`, `book3s_hv_ras.c`, `book3s_hv_tm.c`, and the PMU/TM helpers used on entry and exit.
- Its save-area conventions must match the C-side expectations in `struct kvm_vcpu`, `struct kvmppc_vcore`, and PACA `kvm_hstate`.
- Host-mode handlers and QEMU-visible exits depend on the trap numbers and saved state this file produces.
- Timing support under `CONFIG_KVM_BOOK3S_HV_P8_TIMING` spans both this file and the C timing accumulators.

## Risks
- This is hand-written assembly for the most privileged, timing-sensitive path in the subsystem. Incorrect offset, ordering, or feature-guard changes can catastrophically break guest entry/exit.
- Multi-threaded vcore coordination is encoded through shared words and spin-wait loops; subtle reordering bugs can deadlock or desynchronize primary/secondary threads.
- The file spans normal execution, hypercalls, fault handling, cede, TM, PMU, and emergency failure paths, so refactors easily produce cross-path regressions.
- C and assembly must agree exactly on structure layout and semantics; stale offsets or field meaning changes are especially dangerous here.

## Test/Build Signals
- Compile-time signal: Book3S HV real-mode support with architecture-dependent feature sections assembled in or out.
- Functional signal: guest entry/exit, real-mode hypercalls, cede wakeups, fault reflection, and external interrupt behavior all directly exercise this file.
- Regression signal: hangs during guest entry/exit, lost wakeups after `H_CEDE`, bad trap routing, or impossible guest register corruption usually implicate this file first.
