# Research: sources/linux/arch/powerpc/kvm/book3s_emulate.c

## Purpose

`book3s_emulate.c` implements privileged instruction emulation for Book3S KVM guests running in the PR path. Its job is to decode trapped guest instructions, update vCPU architectural state, invoke MMU helpers for segment/TLB/SLB operations, and synthesize guest-visible exceptions when an instruction or SPR access is illegal for the current privilege level or facility state.

## Important APIs And Data Structures

- `kvmppc_core_emulate_op_pr(struct kvm_vcpu *vcpu, unsigned int inst, int *advance)`: main opcode decoder for privileged instructions, hypercalls, SLB operations, TLB invalidations, and some transactional-memory instructions.
- `kvmppc_core_emulate_mtspr_pr(struct kvm_vcpu *vcpu, int sprn, ulong spr_val)`: emulates guest writes to selected SPRs.
- `kvmppc_core_emulate_mfspr_pr(struct kvm_vcpu *vcpu, int sprn, ulong *spr_val)`: emulates guest reads from selected SPRs.
- `spr_allowed(...)`: central privilege filter that distinguishes problem, supervisor, and hypervisor access and additionally restricts PAPR guests.
- `struct kvm_vcpu`: primary state carrier; the file updates MSR, PC, SRR0/SRR1, GPRs, CCR/CR, TM state, and Book3S-specific arch fields.
- `struct kvmppc_bat`: BAT representation used by `kvmppc_set_bat()` and `kvmppc_find_bat()` to convert raw SPR values into decoded IBAT/DBAT fields.
- `vcpu->arch.mmu`: MMU callback table used for `mfsrin`, `mtsrin`, `tlbie`, `slbmte`, `slbie`, `slbia`, and `slbfee`.
- Transactional memory helpers under `CONFIG_PPC_TRANSACTIONAL_MEM`: `kvmppc_emulate_treclaim`, `kvmppc_emulate_trchkpt`, `kvmppc_emulate_tabort`, plus TM save/restore copy helpers.

## Control Flow

- The opcode path starts in `kvmppc_core_emulate_op_pr()`.
- It first decodes the major opcode with `get_op(inst)`, then dispatches on extended opcodes for opcode groups 19 and 31.
- Return-from-interrupt instructions restore guest PC/MSR from SRR0/SRR1 and can suppress or preserve TM state transitions.
- System register moves read or update guest-visible state directly through KVM accessors, or route to MMU callbacks for segment and TLB operations.
- PAPR hypercalls are recognized via the reused fake `SC1` opcode path. If in supervisor mode with PAPR enabled, the handler either completes internally via `kvmppc_h_pr()` or fills `vcpu->run->papr_hcall`, sets `KVM_EXIT_PAPR_HCALL`, marks `hcall_needed`, and exits to userspace.
- Unsupported or privilege-violating instructions return `EMULATE_FAIL`, or queue a program exception and return `EMULATE_AGAIN` when the guest should re-enter through the exception path.
- The SPR write path decodes specific SPR numbers, updates saved guest state, and flushes MMU state when BAT changes can invalidate cached translations.
- The SPR read path mirrors that structure, exposing saved architectural state or returning zeros for some architecturally inert fields.

## Dependencies

- Architecture headers such as `asm/kvm_ppc.h`, `asm/kvm_book3s.h`, `asm/reg.h`, `asm/tm.h`, and `asm/disassemble.h`.
- Internal Book3S helpers from `book3s.h`.
- Numerous KVM accessors such as `kvmppc_get_msr`, `kvmppc_set_msr`, `kvmppc_set_pc`, `kvmppc_set_gpr`, `kvmppc_core_queue_program`, and `kvmppc_trigger_fac_interrupt`.
- MMU-side callbacks embedded in `vcpu->arch.mmu`.
- Optional transactional-memory infrastructure guarded by `CONFIG_PPC_TRANSACTIONAL_MEM`.

## Integration Points

- Feeds directly into the Book3S PR vCPU run loop as the privileged-instruction emulation backend.
- Bridges guest traps to userspace when hypercalls need `KVM_RUN` handling.
- Coordinates with MMU code via segment, BAT, SLB, and TLB helpers.
- Updates Book3S-specific per-vCPU state that later guest entry code consumes.
- Uses host TM save/restore helpers so guest transactional state survives emulated TM instructions.

## Risks

- Privilege handling is subtle: `spr_allowed()` combines guest MSR state with PAPR restrictions, so a wrong check can expose hypervisor-only state or break legal supervisor accesses.
- BAT writes flush broad MMU state; mistakes here can leave stale guest translations or create unnecessary performance cliffs.
- TM emulation has multiple state-machine constraints around active vs suspended transactions; incorrect MSR/TEXASR handling can corrupt guest recovery semantics.
- The fake `SC1` opcode path depends on exact guest mode and endian handling, including a legacy little-endian workaround for broken early guests.
- Many paths fall back to `EMULATE_FAIL`; callers must reflect that correctly or guest-visible behavior diverges from architecture rules.

## Test/Build Signals

- The file is heavily feature-gated by `CONFIG_PPC_BOOK3S_64` and `CONFIG_PPC_TRANSACTIONAL_MEM`, so build coverage depends on architecture configuration.
- There are no selftests in the file; validation signals are indirect and come from whether trapped guest instructions resume, re-enter, or exit userspace correctly.
- `pr_info_ratelimited` on invalid SPR writes is a runtime diagnostic that can help confirm decode coverage during guest bring-up.
- The presence of explicit exception queueing (`SRR1_PROGPRIV`, `SRR1_PROGILL`, `SRR1_PROGTM`) indicates expected behavioral checkpoints for guest functional testing.
