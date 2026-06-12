# Research: sources/linux/tools/testing/selftests/kvm/arm64/at.c

## Purpose
`at.c` tests KVM emulation of ARM address-translation (`AT`) instructions in EL2&0 and EL1&0 translation regimes, especially access-flag behavior with and without hardware access-flag support.

## Important APIs/data structures
`TEST_ADDR` is the guest virtual/physical address under test. `ptep_hva` points to the host mapping of the guest PTE so userspace can clear `PTE_AF`. `test_at_insn()` emits an AT operation, reads `PAR_EL1`, and checks either an access-flag fault or a resolved normal-memory PA. `test_at()` runs EL2 AT instructions, copies EL1 state to EL12 registers, disables stage-2 translation, and runs EL1 AT instructions.

## Control flow
The guest clears `TCR_HA`, runs `test_at(true)`, then if HAFDBS is implemented enables `TCR_HA` and runs `test_at(false)`. Before each AT instruction, the guest sends `GUEST_SYNC(CLEAR_ACCESS_FLAG)`. The host handles that sync by clearing the PTE access flag and reloading the page-table memslot to invalidate stage-2 mappings, then resumes the vCPU until `GUEST_DONE`.

## Dependencies
The test depends on `KVM_CAP_ARM_EL2`, `kvm_util.h`, `processor.h`, `test_util.h`, `ucall.h`, and system-register definitions from `<asm/sysreg.h>`. It relies on `virt_get_pte_hva_at_level()`, `vm_mem_region_reload()`, and EL2-capable vCPU creation.

## Integration points
`Makefile.kvm` builds it as `arm64/at`. It directly exercises KVM’s nested/EL2 vCPU mode and page-table manipulation helpers.

## Risks
The test intentionally uses a macro hack to issue AT instructions via `write_sysreg_s()`. Speculative setting of access flags is mitigated by host-side clearing and memslot reload, but changes to page-table invalidation can affect reliability. It skips entirely without EL2 support and partially exits early without HAFDBS.

## Test/build signals
Pass is a guest `UCALL_DONE` with no assertion. Failures usually identify mismatched PAR fault status, fault status code, memory attributes, shareability, or physical address.
