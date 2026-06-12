# Research: sources/linux/tools/testing/selftests/kvm/x86/sev_smoke_test.c

## Purpose
This smoke test verifies basic SEV, SEV-ES, and SNP guest launch behavior. It checks guest-visible SEV MSR bits, control-register/MSR round trips, shutdown behavior, and VMSA XSAVE synchronization for encrypted guests.

## Important APIs/Data Structures
The file uses SEV helpers such as `vm_sev_create_with_one_vcpu()`, `vm_sev_launch()`, `is_sev_es_vm()`, and `vm_alloc_shared()`. It tests `MSR_AMD64_SEV`, `MSR_AMD64_SEV_ES_GHCB`, `GHCB_MSR_TERM_REQ`, `KVM_SYSTEM_EVENT_SEV_TERM`, and XSAVE state through `struct kvm_xsave`.

## Control Flow
`main()` requires SEV, always runs the SEV case, and conditionally runs SEV-ES and SNP. `test_sev_smoke()` runs debug/no-debug policy variants, shutdown tests for encrypted-state guests, and VMSA XSAVE sync when XCR support is sufficient. SEV guests use ucalls; SEV-ES/SNP guests terminate through GHCB MSR protocol.

## Dependencies
The test depends on AMD SEV hardware, optional SEV-ES/SNP features, GHCB exit handling, XCRS support for the XSAVE subtest, and math/XMM/YMM state availability.

## Integration Points
It connects encrypted VM creation, guest policy selection, VMSA state setup, shared decrypted memory, and KVM system-event exits.

## Risks
The inline `guest_code_xsave` path runs before compiled C code and is sensitive to calling convention and XSAVE mask assumptions. SNP policy differences require preserving debug policy handling.

## Test/Build Signals
Pass signals include expected `UCALL_DONE`, expected SEV termination system event, successful shutdown exits, and byte-for-byte XSAVE comparison. Missing features cause conditional skips through `TEST_REQUIRE` or subtest gating.
