# Research: sources/linux/arch/powerpc/kvm/book3s_64_vio.c

## Purpose
This file implements sPAPR TCE virtualization for 64-bit Book3S KVM. It creates guest-visible TCE tables, mmaps them to userspace on demand, attaches host IOMMU groups, and services the `H_PUT_TCE`, `H_PUT_TCE_INDIRECT`, `H_STUFF_TCE`, and `H_GET_TCE` hypercalls.

## Important APIs/data structures
Core APIs include `kvm_vm_ioctl_create_spapr_tce()`, `kvm_spapr_tce_attach_iommu_group()`, `kvm_spapr_tce_release_iommu_group()`, `kvmppc_h_put_tce()`, `kvmppc_h_put_tce_indirect()`, `kvmppc_h_stuff_tce()`, and `kvmppc_h_get_tce()`. Important structures are `struct kvmppc_spapr_tce_table`, which owns guest TCE storage and attached IOMMU tables, and `struct kvmppc_spapr_tce_iommu_table`, which refcounts host IOMMU-table attachments.

## Control flow
VM setup starts with `kvm_vm_ioctl_create_spapr_tce()`, which validates table geometry, accounts locked memory, allocates a lazily populated table object, and returns an anon-inode FD whose `mmap` faults in individual TCE pages on demand. Hypercall handlers first locate the `liobn`, validate the IOBA range and TCE content, translate guest TCEs to userspace addresses, then update every attached host IOMMU table before writing the guest TCE into the emulated table. Indirect and stuff variants loop over multiple entries; get simply reads back the stored guest value.

## Dependencies
The file depends on the PowerPC IOMMU/TCE stack, anon-inode file infrastructure, KVM memslot translation helpers, SRCU, and RCU-protected list handling. It also consumes host mm-IOMMU helpers such as `mm_iommu_lookup()`, `mm_iommu_ua_to_hpa()`, and `iommu_tce_xchg_no_kill()`.

## Integration points
This code is enabled by `CONFIG_SPAPR_TCE_IOMMU` and is wired into VM lifecycle through the `spapr_tce_tables` list initialized in `book3s.c`. Userspace management tools interact with it through the create-TCE ioctl and the returned FD; guest firmware and kernels interact with it through sPAPR hypercalls.

## Risks
The file sits on a security boundary between guest DMA intent and host IOMMU programming. Validation must ensure guest-provided TCEs only resolve to registered userspace mappings. The indirect hypercall intentionally re-reads user memory after validation, relying on downstream revalidation to remain safe; that is robust but makes failure modes harder to reason about. Reference-counting and RCU teardown around attached IOMMU tables are also easy places to leak or race.

## Test/build signals
Build coverage requires `CONFIG_SPAPR_TCE_IOMMU` on Book3S 64-bit KVM. Runtime signals include successful table creation and mmap, attach/detach of IOMMU groups, correct hypercall return codes for valid and invalid mappings, and clean teardown without leaked locked memory or dangling table references.
