# Research: sources/linux/arch/arm64/include/asm/kvm_pkvm.h

## Purpose
Declares the arm64 protected KVM host-side interface and the sizing helpers used to pre-provision EL2 memory for pKVM metadata, stage-1/stage-2 page tables, FFA proxying, and host SVE save areas.

## Important APIs/Data Structures
Important interfaces are `pkvm_init_host_vm()`, `pkvm_create_hyp_vm()`, `pkvm_destroy_hyp_vm()`, `pkvm_create_hyp_vcpu()`, `kvm_pkvm_ext_allowed()`, `kvm_pkvm_ioctl_allowed()`, sizing helpers such as `hyp_vmemmap_pages()`, `hyp_vm_table_pages()`, `hyp_s1_pgtable_pages()`, `host_s2_pgtable_pages()`, `hyp_ffa_proxy_pages()`, `pkvm_host_sve_state_size()`, `struct pkvm_mapping`, and the pKVM stage-2 page-table wrappers mirroring the generic `kvm_pgtable` API.

## Control Flow
The file first exposes lifecycle hooks for creating protected hypervisor-side VM objects, then implements policy helpers that decide which KVM capabilities and ioctls are permitted under pKVM. After that it computes worst-case page requirements by iterating the hypervisor memblock array, budgeting page-table depth, optional selftest pages, FFA mailboxes and fragmented descriptors, and host SVE state buffers.

## Dependencies
Depends on arm FFA types, memblock descriptions exported by the nVHE hypervisor, scatterlist sizing, `kvm_host.h`, and the generic KVM page-table library.

## Integration Points
Used by pKVM initialization, host capability filtering, memory budgeting during EL2 setup, and the protected stage-2 mapping code that manages guest ownership and host sharing/donation operations.

## Risks
Sizing helpers are security- and reliability-critical because pKVM relies on static early provisioning. Underestimating any budget can strand EL2 without space for page tables or metadata, while permissive capability filtering can expose features the protected model cannot safely support.

## Test/Build Signals
Signals are successful pKVM bring-up, correct rejection of unsupported ioctls/capabilities such as guest MTE, and stable protected-VM creation with enough reserved EL2 memory for page tables and FFA proxying.
