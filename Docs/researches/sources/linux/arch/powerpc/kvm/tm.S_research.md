# Research: sources/linux/arch/powerpc/kvm/tm.S

## Purpose
Implements low-level save and restore helpers for PowerPC transactional-memory guest state so KVM can context-switch TM-active guests without losing checkpointed or live transactional registers.

## Important APIs/Data Structures
The core routines are `__kvmppc_save_tm` and `__kvmppc_restore_tm`, plus PR-callable wrappers `_kvmppc_save_tm_pr` and `_kvmppc_restore_tm_pr`. The code uses many `VCPU_*_TM` offsets to store transactional GPRs, CR, DSCR, LR/CTR/XER/TAR/AMR/PPR, FP/VR state, and TM SPRs like `TFHAR`, `TFIAR`, and `TEXASR`.

## Control Flow
Save begins by enabling TM/FP/VMX/VSX in MSR, checking whether guest TM was active, and if so reclaiming the transaction with `TRECLAIM` after optionally saving host non-volatiles. It then copies checkpointed GPRs, CR/DSCR, SPRs, FP/VR state, and TM SPRs into the vCPU structure, restoring host values where needed. Restore performs the reverse: it stages TM SPRs, loads saved FP/VR and checkpointed SPR/GPR state, uses `TRECHKPT` to rebuild checkpointed TM state, then restores host non-volatiles and MSR bits as requested.

## Dependencies
Depends on TM-related assembler macros, PACA scratch fields, save/restore helpers like `store_fp_state` and `store_vr_state`, and `CONFIG_PPC_TRANSACTIONAL_MEM`. It also has a feature-gated path for POWER9 TM HV assist behavior.

## Integration Points
These helpers are called from C by KVM PR/HV code that needs to suspend or resume guest TM state around host scheduling and exit handling. The PR wrappers exist specifically so normal C code can invoke the assembly while preserving required host registers.

## Risks
This is highly privileged, register-dense code where a small ordering bug can corrupt either host or guest TM state. MSR RI handling is deliberately manipulated around unsafe windows, so faults in the wrong place would be catastrophic. The code also assumes offset definitions and external FP/VR save helpers stay exactly synchronized with the vCPU structure layout.

## Test/Build Signals
Build success under TM-enabled PowerPC configs is the first signal. The exported PR wrapper symbols show the intended external contract. Runtime validation needs TM-active guest save/restore scenarios, including non-volatile preservation and edge cases where guest `TEXASR` state is malformed.
