# Research: sources/linux/tools/testing/selftests/kvm/lib/x86/sev.c

## Purpose
Implements SEV, SEV-ES, and SNP VM initialization and launch helpers for x86 KVM selftests.

## Important APIs/Data Structures
- `encrypt_region()` iterates a memory region's protected sparsebit pages and registers or launch-updates encrypted/private pages.
- `sev_vm_init()`, `sev_es_vm_init()`, and `snp_vm_init()` issue the appropriate SEV initialization ioctls for default or typed VMs.
- `sev_vm_launch()`, `sev_vm_launch_measure()`, and `sev_vm_launch_finish()` drive the legacy SEV launch sequence.
- `snp_vm_launch_start()`, `snp_vm_launch_update()`, and `snp_vm_launch_finish()` drive the SNP launch sequence.
- `vm_sev_create_with_one_vcpu()` creates a typed SEV VM with one vCPU.
- `vm_sev_launch()` selects SNP versus legacy launch flow.

## Control Flow
Initialization chooses `KVM_SEV_INIT`, `KVM_SEV_ES_INIT`, or `KVM_SEV_INIT2` based on VM type. Legacy launch starts, verifies status, encrypts all protected pages in all memslots, optionally updates VMSA for SEV-ES, measures, and finishes. SNP launch enables the map-GPA-range hypercall exit, starts, marks protected pages private, sends launch-update data with page type normal, and finishes.

## Dependencies
Includes `sev.h`. Uses sparsebit iteration over `region->protected_phy_pages`, KVM SEV ioctls, VM memory privacy helpers, GPA/HVA translation helpers, and VM region hash traversal.

## Integration Points
`processor.c` opens `/dev/sev` and initializes C-bit address properties for SEV VMs. Tests creating protected VMs use these helpers to launch before running guest code. The pre-fault memory test in this group can create software-protected/private memory but the SEV helpers are the encrypted launch analog for x86.

## Risks
Launch flows are stateful and assert exact guest status transitions. Sparsebit iteration deliberately handles wraparound edge cases; wrong protected-page metadata can omit encryption or update the wrong GPA range. SNP requires private memory state and launch update data to agree.

## Test/Build Signals
Runtime signals are successful SEV/SNP ioctls and expected guest status values. Build depends on SEV ioctl structures and helper declarations from the selftest headers.
