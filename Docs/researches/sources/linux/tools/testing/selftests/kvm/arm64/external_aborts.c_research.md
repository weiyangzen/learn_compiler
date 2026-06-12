# Research: sources/linux/tools/testing/selftests/kvm/arm64/external_aborts.c

## Purpose
`external_aborts.c` tests userspace injection and guest delivery of synchronous external aborts and SError exceptions in arm64 KVM. It covers MMIO abort cancellation, NISV exits, masked/unmasked SError behavior, stage-1 page-table-walk aborts, EASE routing, and an EL2 AMO case.

## Important APIs/data structures
`MMIO_ADDR` is the test MMIO IPA. `EXPECTED_SERROR_ISS` is the expected RAS syndrome payload. `vm_create_with_dabt_handler()` creates a VM, installs a DABT handler, and maps the MMIO address. `vcpu_inject_sea()` and `vcpu_inject_serror()` set `struct kvm_vcpu_events` exception fields. Guest handlers validate ESR EC/FSC/ISS and expected PCs.

## Control flow
`main()` runs targeted subtests in sequence: MMIO abort, MMIO NISV failure without cap, MMIO NISV with userspace exit and SEA injection, unmasked/masked/emulated SError, EASE routing, S1PTW abort, and EL2 AMO if EL2 is supported. Each subtest creates a short-lived VM, drives one or more `vcpu_run()` calls, validates KVM exit reason or errno, injects pending exceptions where needed, and expects guest completion or assertion failure reporting.

## Dependencies
The file depends on `processor.h` and `test_util.h` plus KVM helpers brought through those headers. Runtime dependencies include arm64 KVM exception event injection, `KVM_CAP_ARM_NISV_TO_USER` for the NISV path, RAS ID register behavior, and optional EL2 support.

## Integration points
`Makefile.kvm` builds it as `arm64/external_aborts`. It validates both KVM UAPI exits (`KVM_EXIT_MMIO`, `KVM_EXIT_ARM_NISV`) and guest architectural exception delivery after userspace calls `vcpu_events_set()`.

## Risks
SError timing and masking semantics are subtle; the test uses ISBs and explicit local SError enable/disable points. Feature-specific paths are skipped or gated, but hard-coded ESR expectations must track architecture/KVM behavior. The S1PTW test edits a guest PTE to a bad PA based on `vm->pa_bits`, so page-table format assumptions matter.

## Test/build signals
Pass is silent completion of all subtests. Failures identify unexpected KVM exit reasons, errno values, ESR fields, FAR/PC values, or guest assertion failures.
