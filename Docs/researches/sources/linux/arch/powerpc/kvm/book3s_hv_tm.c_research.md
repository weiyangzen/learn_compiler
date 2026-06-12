# Research: sources/linux/arch/powerpc/kvm/book3s_hv_tm.c

## Purpose
This file emulates transactional-memory (TM) instructions for POWER9 HV guests in the softpatch path, especially on processors where certain TM state transitions cannot be executed directly and must be reconstructed in host virtual mode.

## Important APIs/Data Structures
- `kvmhv_p9_tm_emulation()`: the sole exported entry point. It decodes the trapped TM-related instruction in `vcpu->arch.emul_inst` and emulates it against the guest’s saved TM state.
- `emulate_tx_failure()`: synthesizes TEXASR/TFIAR state for transaction failure/rollback cases.
- It operates directly on `vcpu->arch.shregs.msr`, `regs.nip`, `texasr`, `tfiar`, `tfhar`, `fscr`, `hfscr`, `bescr`, `ebbrr`, and checkpointed register state.

## Control Flow
- The function first rewinds NIP because the TM softpatch interrupt reports the next instruction rather than the faulting one.
- It masks decoding through `PO_XOP_OPCODE_MASK` and handles a small set of instructions: `rfid`, `rfebb`, `mtmsrd`, `tsr.` (`tsuspend`/`tresume`), `treclaim.`, and `trechkpt.`.
- For each instruction, it checks privilege/facility availability using HFSCR/FSCR/MSR rules, and either queues the correct guest interrupt or updates guest TM state directly.
- `rfid`, `rfebb`, and `mtmsrd` mainly reconstruct suspended-to-transactional transitions.
- `tsr.` updates CR0 and moves between suspended and transactional TM states when legal.
- `treclaim.` may synthesize TEXASR failure state, roll back from checkpointed state with `copy_from_checkpoint()`, clear transaction state, and advance NIP.
- `trechkpt.` verifies that a prior failure summary exists, copies live state to checkpointed state with `copy_to_checkpoint()`, moves back to suspended state, and advances NIP.
- Unknown instructions fall back to queuing a program interrupt with `SRR1_PROGILL`.

## Dependencies
- Book3S KVM TM helpers such as `copy_from_checkpoint()` and `copy_to_checkpoint()`.
- PowerPC TM, FSCR/HFSCR, TEXASR, and EBB definitions from architecture headers.
- Guest interrupt queue helpers: `kvmppc_core_queue_program()` and `kvmppc_book3s_queue_irqprio()`.

## Integration Points
- Called from the POWER9 guest exit path when a TM softpatch interrupt occurs and early real-mode handling cannot fully resolve it.
- Shares facility-availability semantics with the generic HFSCR/FSCR fault path.
- Depends on TM save/restore code in the entry/exit path to have already preserved checkpointed or suspended state correctly.

## Risks
- TM semantics are delicate and instruction-specific. Small mistakes can corrupt guest checkpointed state or produce architecturally wrong failure causes.
- The function relies on exact assumptions about when the softpatch path triggers and what NIP/MSR/checkpointed state look like on entry.
- Some instruction forms intentionally ignore reserved bit 31 due to POWER9 behavior; changing that could break compatibility with real hardware traps.

## Test/Build Signals
- Compile-time signal: only relevant with transactional memory support enabled.
- Functional signal: guest TM workloads using suspend/resume, reclaim, checkpoint, and EBB interactions should either complete correctly or receive the architecturally expected guest interrupts.
- Regression signal: repeated TM bad-thing program interrupts, wrong TEXASR contents, or NIP not advancing as expected point directly at this emulation path.
