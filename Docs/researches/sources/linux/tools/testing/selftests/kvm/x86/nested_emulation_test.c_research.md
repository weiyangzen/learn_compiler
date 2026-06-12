# Research: sources/linux/tools/testing/selftests/kvm/x86/nested_emulation_test.c

## Purpose
Tests that forced-emulated L2 instructions still produce correct nested VM-exit reasons and instruction lengths for intercepted PAUSE and HLT.

## Important APIs/Data Structures
Uses `struct emulated_instruction`, a forced-emulation prefix byte sequence `kvm_fep`, a writable `l2_guest_code` buffer, VMX/SVM intercept controls, and exception payload capability.

## Control Flow
The guest initializes nested VMX or SVM, points L2 RIP at a code buffer containing `KVM_FEP` followed by the target instruction, and intercepts PAUSE and HLT. For each instruction it launches/resumes L2, reads the nested exit reason and instruction length from VMCS/VMCB state, and compares them with the table. INT3 padding catches missed intercepts as shutdown-like failures.

## Dependencies
Requires forced emulation and VMX or SVM nested support.

## Integration Points
Covers KVM's forced-emulation path inside L2, nested intercept reporting, VM exit instruction length fields, and exception payload capability setup.

## Risks
Only PAUSE and HLT are covered. Instruction buffer construction assumes opcode arrays are zero-terminated within 15 bytes.

## Test/Build Signals
Passes when both tested instructions report expected nested exit reason and length, ending with `UCALL_DONE`.
