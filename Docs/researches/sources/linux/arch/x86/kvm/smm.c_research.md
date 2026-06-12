# Research: sources/linux/arch/x86/kvm/smm.c

## Purpose
`smm.c` implements x86 KVM System Management Mode transitions. It saves vCPU architectural state into the SMRAM save-state area on SMI entry, reinitializes the processor into SMM execution state, and restores guest state on `RSM`, including 32-bit and 64-bit layouts.

## Important APIs/data structures
- Layout validation: `check_smram_offsets()` cross-checks C struct offsets against architectural SMRAM offsets.
- SMM state-change hooks: `kvm_smm_changed()`, `process_smi()`, and `enter_smm()`.
- Save helpers: `enter_smm_get_segment_flags()`, `enter_smm_save_seg_32()`, `enter_smm_save_seg_64()`, `enter_smm_save_state_32()`, `enter_smm_save_state_64()`.
- Restore helpers: `rsm_set_desc_flags()`, `rsm_load_seg_32()`, `rsm_load_seg_64()`, `rsm_enter_protected_mode()`, `rsm_load_state_32()`, and `rsm_load_state_64()`.
- Main exit path: `emulator_leave_smm()`.
- Uses `union kvm_smram` from `smm.h` as the 512-byte save-state image.

## Control flow
- `process_smi()` marks `smi_pending` and requests event processing.
- `enter_smm()` validates the SMRAM layout, serializes current vCPU state into a zeroed 512-byte SMRAM image, lets vendor code perform architecture-specific SMM entry work, marks the vCPU in SMM, writes the SMRAM image to guest memory at `smbase + 0xfe00`, and resets architectural execution state to the SMM entry environment (real mode-ish CR0/CR4/segments/IDT/RIP state).
- `kvm_smm_changed()` flips SMM-related hflags, schedules event reprocessing on exit, clears PDPTRs-from-userspace, and resets MMU context.
- `emulator_leave_smm()` reads back SMRAM, undoes NMI masking, clears SMM state, steps the vCPU back through safe transitional control-register states, lets vendor code finish leaving SMM, and restores either the 32-bit or 64-bit guest architectural image.
- `rsm_enter_protected_mode()` carefully sequences CR3/CR4/CR0 updates, including PCID-specific constraints.

## Dependencies
- Uses many x86 backend hooks from `x86.h`, cached-reg helpers, the emulator context API, CPUID capability checks, and tracepoints.
- Depends on the packed SMRAM layout definitions in `smm.h` and on guest-memory access helpers for reading/writing the save-state area.

## Integration points
- Invoked by SMI event injection and by the instruction emulator when handling `RSM`.
- Resets MMU context and touches CPUID dynamic bits, so SMM transitions influence broader vCPU execution state.
- Vendor hooks `enter_smm()` / `leave_smm()` allow VMX/SVM-specific guest-mode handling.

## Risks
- SMM transitions are state-dense and ordering-sensitive; incorrect CR0/CR4/EFER sequencing can make the restored guest state architecturally invalid.
- The file explicitly notes flawed handling when leaving SMM to L2 guest mode; nested virtualization interactions are a known risk area.
- Failure during entry kills the VM because partial state transitions are unsafe to recover from.

## Test/build signals
- `ASSERT_STRUCT_OFFSET` and `BUILD_BUG_ON(sizeof(union kvm_smram) != 512)` provide strong layout validation.
- Runtime safety checks use `WARN_ON_ONCE`, VM-death fallback, and emulator error returns (`X86EMUL_UNHANDLEABLE`).
- Tracepoint `trace_kvm_smm_transition` gives entry/exit visibility.
