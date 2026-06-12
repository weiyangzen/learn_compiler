# Research: sources/linux/tools/testing/selftests/kvm/x86/vmx_nested_la57_state_test.c

## Purpose
This test verifies nested VMX state save/restore when L1 uses 5-level paging while L2 uses 4-level paging. It targets canonical-address checks that depend on the correct guest CR4.LA57 context.

## Important APIs/Data Structures
The test uses `struct vmx_pages`, `struct kvm_x86_state`, VMCS fields `GUEST_CR3` and `GUEST_CR4`, and a `GS_BASE` value that is canonical only with LA57.

## Control Flow
L1 sets `MSR_GS_BASE` to an LA57-only canonical address, prepares VMX, points L2 CR3 at L1's PML4, clears L2 CR4.LA57, and launches L2. L2 syncs to host, host saves and restores state in a recreated VM, and L2 then exits through VMCALL.

## Dependencies
The test requires VMX, LA57, and `KVM_CAP_NESTED_STATE`. It identity maps the PML5 page so L1 can find the PML4.

## Integration Points
It integrates nested VMX state migration, 5-level host guest paging, 4-level nested guest paging, and model-specific canonicality validation.

## Risks
The test is sensitive to page-table layout assumptions in selftests. Incorrect CR3/PML5 mapping setup can fail before reaching the KVM bug surface.

## Test/Build Signals
Success is a stage-1 sync save/restore followed by `UCALL_DONE`. The test skips without VMX, LA57, or nested-state capability.
