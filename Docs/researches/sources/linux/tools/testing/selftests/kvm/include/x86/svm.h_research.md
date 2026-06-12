# Research: sources/linux/tools/testing/selftests/kvm/include/x86/svm.h

## Purpose
Defines AMD SVM/VMCB data structures, intercept bits, control fields, event-injection masks, and selector encodings for nested SVM selftests.

## Important APIs/data structures
SVM exit/intercept enums, `struct hv_vmcb_enlightenments`, `struct vmcb_control_area`, `struct vmcb_seg`, `struct vmcb_save_area`, `struct vmcb`, TLB-control constants, virtual interrupt masks, IOIO masks, SVM capability masks, and event injection/exit info masks.

## Control flow
Nested SVM tests allocate a VMCB, fill control/save areas, set intercepts and event injection fields, then execute guest transitions through helpers declared elsewhere.

## Dependencies
Uses x86 control-bit definitions from processor contexts and standard integer types.

## Integration points
Included by `svm_util.h`, SEV helpers, and nested SVM tests.

## Risks
Packed VMCB layout must match AMD architecture. Intercept bit indexes and event masks are dense and easy to set incorrectly.

## Test/build signals
Nested SVM tests validate VMRUN exits, intercept handling, event injection, and VMCB state preservation.
