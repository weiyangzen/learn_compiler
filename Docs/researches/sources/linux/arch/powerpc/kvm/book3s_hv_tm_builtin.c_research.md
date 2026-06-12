# Research: sources/linux/arch/powerpc/kvm/book3s_hv_tm_builtin.c

## Purpose
This file provides narrow transactional-memory emulation helpers for Book3S HV guests on POWER9 when the guest is in real suspend mode. It handles a small set of TM-sensitive instructions early enough to avoid dooming the guest transaction, and it also provides rollback logic for restoring guest checkpointed state when returning to a transactional guest.

## Important APIs/Data Structures
- `int kvmhv_p9_tm_emulation_early(struct kvm_vcpu *vcpu)`: decodes `vcpu->arch.emul_inst` and emulates selected instructions in-place.
- `void kvmhv_emulate_tm_rollback(struct kvm_vcpu *vcpu)`: restores non-transactional state from checkpointed guest TM state.
- Core fields read or updated:
  - `vcpu->arch.shregs.msr`, `srr0`, `srr1`
  - `vcpu->arch.regs.nip`, `ccr`
  - `vcpu->arch.cfar`, `tfhar`
  - `vcpu->arch.vcore->pcr`, `vcpu->arch.hfscr`
- External helpers and SPR access:
  - `sanitize_msr()`
  - `copy_from_checkpoint()`
  - `mfspr()/mtspr()` for `BESCR`, `EBBRR`, TM SPRs

## Control Flow
- `kvmhv_p9_tm_emulation_early()` masks/decodes the trapped instruction and handles four cases:
  - `RFID`: restores guest `SRR1/SRR0` into active MSR/NIP for the suspend-to-transactional transition.
  - `RFEBB`: validates privilege and EBB facility state, adjusts `BESCR`, sets transactional TS state, and branches to `EBBRR`.
  - `MTMSRD`: loads the target MSR from a guest GPR, preserves LE, sanitizes it, and installs the new suspended-to-transactional state.
  - `TSR`: validates TM availability, optionally performs `tresume`, and sets CR0 to the success pattern expected by the ISA.
- If the instruction is not one of the supported forms, the function returns `0` so normal emulation/exit handling can continue elsewhere.
- `kvmhv_emulate_tm_rollback()` is the inverse path used when re-entering a transactional guest:
  - clears `MSR_TS` to non-transactional,
  - restores `NIP` from `TFHAR`,
  - copies checkpointed registers back,
  - sets CR0 to the rollback status code.

## Dependencies
- Depends on Book3S KVM vCPU layout from `<asm/kvm_ppc.h>` and `<asm/kvm_book3s*.h>`.
- Uses TM/MSR definitions from `<asm/reg.h>` and instruction encodings from `<asm/ppc-opcode.h>`.
- Assumes surrounding HV KVM code has already identified real-suspend guest state before calling into this file.

## Integration Points
- Called from the HV TM emulation/guest re-entry path, not from the general PR-mode exit path.
- Shares guest TM state conventions with broader Book3S TM support, especially checkpoint restore and shadow register handling.
- The rollback helper is part of the return-to-guest sequence when a transactional guest must resume from checkpointed state.

## Risks
- The file intentionally emulates only a tiny opcode subset; any TM-related edge case outside those opcodes must be handled elsewhere.
- Two comments note missing privilege checks around `RFID` and `MTMSRD`, so callers rely on surrounding code to keep those paths safe.
- Host SPR reads/writes (`BESCR`, `EBBRR`) make the implementation sensitive to host CPU feature availability and calling context.
- The `TSR` handling explicitly accepts an architecturally invalid bit-31 form based on POWER9 documentation, so portability to other interpretations would need scrutiny.

## Test/Build Signals
- Build-time inclusion is controlled by the Book3S HV/TM configuration path through the surrounding KVM PowerPC code.
- There are no self-tests in this file; validation depends on TM-enabled guest resume/rollback behavior and successful execution of trapped `rfid`, `rfebb`, `mtmsrd`, and `tsr` flows.
- The small surface area and lack of exported symbols suggest regressions show up as guest TM resume failures rather than standalone build failures.
