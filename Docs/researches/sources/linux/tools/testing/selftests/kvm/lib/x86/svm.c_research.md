# Research: sources/linux/tools/testing/selftests/kvm/lib/x86/svm.c

## Purpose
Provides x86 nested SVM helper routines for KVM selftests, including VMCB allocation, NPT setup, generic VMCB initialization, guest run assembly, and `/dev/sev` opening.

## Important APIs/Data Structures
- `struct gpr64_regs guest_regs` and `u64 rflags` are global save areas used by the assembly SVM run path.
- `vcpu_alloc_svm()` allocates guest pages for `struct svm_test_data`, VMCB, host-save area, and MSR bitmap; it records HVA/GPA metadata and optional nested CR3.
- `vm_enable_npt()` initializes stage-2 NPT page tables with adjusted PTE masks.
- `generic_svm_setup()` enables SVME, sets host-save MSR, initializes VMCB segment/control/save state, intercepts `VMRUN` and `VMMCALL`, and points RIP/RSP at the nested guest.
- `run_guest()` executes `vmload`, `vmrun`, saves/restores GPRs and selected VMCB state, and `vmsave`s afterward.
- `open_sev_dev_path_or_exit()` opens `/dev/sev`.

## Control Flow
Host setup allocates SVM metadata pages and optionally connects the VMCB to an existing stage-2 page table. Guest-side setup writes EFER.SVME, configures segment descriptors from the current guest, initializes control bits and MSR bitmap, and sets guest entry state. `run_guest()` swaps non-RAX GPRs with `guest_regs`, transfers RFLAGS and RAX through VMCB fields, runs the nested guest, then captures exit state.

## Dependencies
Includes `test_util.h`, `kvm_util.h`, `processor.h`, and `svm_util.h`. Depends on AMD SVM instructions/MSRs, VMCB layouts, page allocation/translation helpers, and TDP MMU setup from the processor layer.

## Integration Points
Nested memstress chooses SVM helpers when VMX is unavailable and expects `SVM_EXIT_VMMCALL`. Other nested SVM tests reuse `vcpu_alloc_svm()`, `generic_svm_setup()`, and `run_guest()`.

## Risks
Inline assembly depends on exact offsets in `struct gpr64_regs` and VMCB save fields. The global register save areas make concurrent nested SVM execution risky unless tests serialize or isolate usage. NPT mask handling deliberately drops the C-bit; protected-memory changes need care.

## Test/Build Signals
Runtime assertions check NPT support and nested exit codes. Build requires SVM instruction support in assembler and matching VMCB structure definitions.
