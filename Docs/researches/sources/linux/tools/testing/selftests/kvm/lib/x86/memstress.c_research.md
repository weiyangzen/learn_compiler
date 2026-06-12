# Research: sources/linux/tools/testing/selftests/kvm/lib/x86/memstress.c

## Purpose
Provides x86 nested-virtualization extensions for the generic memstress framework. It runs the normal memstress guest workload inside an L2 guest under either VMX or SVM.

## Important APIs/Data Structures
- `memstress_l2_guest_code()` runs `memstress_guest_code()` and exits L2 with `vmcall()`.
- `memstress_l2_guest_entry` is an assembly entry shim that loads the vCPU id from the stack and calls the C L2 body.
- `l1_vmx_code()` prepares VMX operation, loads a VMCS, prepares an EPT-backed VMCS, launches L2, expects `EXIT_REASON_VMCALL`, and signals done.
- `l1_svm_code()` prepares a VMCB, runs L2, expects `SVM_EXIT_VMMCALL`, and signals done.
- `memstress_nested_pages()` estimates extra page-table/nested-state pages.
- `memstress_setup_nested()` enables TDP, builds identity mappings, allocates VMX/SVM pages per vCPU, and rewrites vCPU state to enter L1 code.

## Control Flow
Host setup first requires TDP support, enables EPT or NPT, identity maps low memory and the memstress region using 1GiB mappings, then allocates nested control structures per vCPU. Each vCPU's RIP and arguments are changed so it starts in L1 code. L1 chooses VMX or SVM based on guest CPUID, creates an L2 stack containing the vCPU id, launches L2, and asserts the expected nested exit after memstress completes.

## Dependencies
Includes memstress, processor, SVM, and VMX helpers. It depends on `kvm_cpu_has_tdp()`, `vm_enable_tdp()`, `tdp_identity_map_1g()`, `vcpu_alloc_vmx()`, `vcpu_alloc_svm()`, `prepare_vmcs()`, `generic_svm_setup()`, and nested run helpers.

## Integration Points
Used by memstress tests that request nested execution. It integrates the generic memstress argument global with x86 TDP mapping and per-vCPU nested-state allocation.

## Risks
Requires VMX or SVM plus TDP support and, for VMX, 1GiB EPT pages. The L2 stack is a small fixed local array. Register and stack setup must match the assembly shim. Identity mappings are broad and assume the test region can be rounded to 1GiB boundaries.

## Test/Build Signals
Runtime assertions check TDP availability, VMX/SVM setup, vmlaunch/vmrun success, and the expected nested exit reason. Build signal requires both VMX and SVM helper APIs to be available on x86.
