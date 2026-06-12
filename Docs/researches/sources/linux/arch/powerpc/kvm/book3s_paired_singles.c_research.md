# Research: sources/linux/arch/powerpc/kvm/book3s_paired_singles.c

## Purpose
This file software-emulates paired-single and selected floating-point operations for Book3S PR guests, especially for GameCube/Wii-era CPUs that expose paired-single behavior. It also covers floating-point loads/stores and PSQ memory operations that need to be emulated in guest context.

## Important APIs/Data Structures
- Main entry point: `int kvmppc_emulate_paired_single(struct kvm_vcpu *vcpu)`
- Memory helpers:
  - `kvmppc_emulate_fpr_load()`
  - `kvmppc_emulate_fpr_store()`
  - `kvmppc_emulate_psq_load()`
  - `kvmppc_emulate_psq_store()`
  - `kvmppc_inject_pf()`
- Paired-single arithmetic helpers:
  - `kvmppc_ps_one_in()`
  - `kvmppc_ps_two_in()`
  - `kvmppc_ps_three_in()`
- Register state:
  - `VCPU_FPR(vcpu, n)` for the high lane
  - `vcpu->arch.qpr[n]` for the low lane
  - `vcpu->arch.fp.fpscr`
- Decode support:
  - opcode constants for PSQ/FPU instructions
  - `inst_get_field()`
  - `kvmppc_inst_is_paired_single()`

## Control Flow
- `kvmppc_emulate_paired_single()`:
  - fetches the trapped instruction with `kvmppc_get_last_inst()`,
  - decodes register fields and the Rc bit,
  - rejects unsupported instructions quickly with `kvmppc_inst_is_paired_single()`,
  - checks `MSR_FP`, queueing `BOOK3S_INTERRUPT_FP_UNAVAIL` if the guest does not currently own FP,
  - enables host kernel FP and dispatches on the opcode.
- Supported flows include:
  - PSQ load/store forms with optional update addressing,
  - paired-single unary/binary/ternary arithmetic using helper wrappers around `fps_*` routines,
  - regular FPR single/double loads and stores,
  - selected scalar FPU arithmetic and conversion instructions that must keep `qpr[]` synchronized.
- Memory helpers route through `kvmppc_ld()`/`kvmppc_st()`:
  - a negative result injects a guest data-storage fault,
  - `EMULATE_DO_MMIO` forwards to KVM MMIO handling,
  - success updates FPR/QPR state directly.
- At the end, Rc-controlled CR updates are written back and host FP is disabled again.

## Dependencies
- Uses Book3S/PowerPC KVM helpers from `<asm/kvm_ppc.h>` and `<asm/kvm_book3s.h>`.
- Depends on floating-point emulation helpers from `<asm/kvm_fpu.h>`.
- Uses instruction decode helpers from `<asm/disassemble.h>`.
- Integrates with the generic KVM MMIO/load/store helpers and guest interrupt queueing.

## Integration Points
- Called from the PR exit path in `book3s_pr.c` when an FP unavailable/programm interrupt is recognized as a paired-single case.
- Shares guest FP ownership logic with the broader PR external-provider handling (`MSR_FP`).
- Feeds guest-visible exceptions via `kvmppc_inject_pf()` and MMIO exits through the standard KVM load/store emulation path.

## Risks
- Several instruction classes are still marked `XXX` or return `EMULATE_FAIL`, notably PS compare and some FPSCR-manipulation behavior.
- The PSQ helpers ignore the `i` quantization selector despite the presence of GQR-related constants, so this file appears to implement raw load/store semantics rather than full quantized PSQ behavior.
- This path borrows host kernel FP state under preemption control; mistakes in save/restore or ownership tracking would corrupt either host or guest FP state.
- The instruction coverage matrix is large and decode-heavy, making silent behavioral mismatches plausible for corner-case guest instruction streams.

## Test/Build Signals
- Build requires paired-single/FPU emulation support in the PowerPC KVM stack.
- Runtime correctness shows up as successful execution of paired-single guest code, correct low-lane `qpr[]` behavior, and proper page-fault/MMIO routing for PSQ memory instructions.
- Unsupported instruction paths should surface as guest program interrupts rather than host crashes or silent state corruption.
