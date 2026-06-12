# Research: sources/linux/arch/powerpc/kvm/book3s_hv_interrupts.S

## Purpose

`book3s_hv_interrupts.S` implements low-level guest entry/exit support code that must run from kernel module memory for Book3S HV guests. It saves essential host state before entering the guest, programs decrementer-related state, jumps through the hypervisor entry trampoline, and restores host register state on return. It also includes a local assembly helper for saving host PMU state.

## Important APIs And Data Structures

- `__kvmppc_vcore_entry`: primary assembly entry point used to transition from host context into guest entry trampoline code and back.
- `kvmhv_save_host_pmu`: local assembly helper that freezes PMU counting, saves MMCR/MMCRA/SIAR/SDAR/SIER/PMC state into the per-CPU host KVM state area, and accounts for POWER8 PMU errata.
- PACA- and host-state offsets such as `HSTATE_DSCR`, `HSTATE_DABR`, `HSTATE_MMCR0`, `HSTATE_PMC1`, and `PACA_PMCINUSE`.
- Stack-frame and non-volatile register macros from the PowerPC assembly headers, such as `SAVE_NVGPRS` and `REST_NVGPRS`.

## Control Flow

- `__kvmppc_vcore_entry` begins by saving LR, building a switch frame on the host stack, and saving non-volatile GPRs plus CR.
- It saves selected host SPR state, specifically DSCR and, conditionally on older CPUs, DABR.
- It calls `kvmhv_save_host_pmu` to snapshot host PMU configuration before guest execution.
- It then transfers the decrementer deadline into the hypervisor decrementer, including a POWER8-specific sequence that temporarily sets `LPCR[HDICE]` before writing `HDEC`.
- Guest entry itself is delegated to `kvmppc_hv_entry_trampoline`.
- On return from the trampoline in virtual mode, the code restores non-volatile host registers and CR, tears down the stack frame, restores LR, and returns.
- `kvmhv_save_host_pmu` first freezes counters, with a special MMCR2 workaround on POWER8, then clears MMCRA side effects, checks whether the host is actively using the PMU, and if so stores MMCR/PMC/SIAR/SDAR/SIER state into the per-CPU host save area.

## Dependencies

- PowerPC assembly support headers including `asm/ppc_asm.h`, `asm/kvm_asm.h`, `asm/reg.h`, `asm/asm-offsets.h`, `asm/exception-64s.h`, and `asm/feature-fixups.h`.
- Exported trampoline symbol `kvmppc_hv_entry_trampoline`.
- PACA and KVM host-state layout offsets shared with C code.
- CPU feature fixup infrastructure to select POWER8-specific or pre-207S-specific sequences.

## Integration Points

- Forms the assembly half of the HV guest entry path used by the C scheduler/run code in the HV backend.
- Relies on common host-state storage that C code later interprets or restores.
- Couples directly to PMU virtualization/switching behavior by saving host PMU state before guest takeover.
- Uses the exported trampoline infrastructure from the Book3S KVM codebase to bridge module-resident assembly with the rest of HV entry logic.

## Risks

- This file operates at the narrowest part of the guest entry path; offset mismatches or register-save mistakes would corrupt host state immediately.
- CPU-feature-conditional sequences are architecture-specific and encode errata workarounds, so “simplifying” them would be dangerous.
- PMU freeze/save ordering is intentional. A bad ordering could lose host PMU state or allow guest execution to perturb host counters.
- The code assumes the trampoline returns with specific register conventions intact; any drift in that contract would break restoration.

## Test/Build Signals

- Build correctness depends on assembly offset/header consistency with the C-side PACA and host-state structures.
- There are no direct tests in the file; practical signals are successful guest entry/exit, preserved host PMU behavior, and absence of host register corruption.
- Feature-fixup sections show that the object is expected to build once but patch behavior for multiple CPU generations at runtime.
